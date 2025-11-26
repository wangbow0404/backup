# 📘 Mobile Forensic Backup Extractor — MCP Tool Specification
## iPhone & Android (Galaxy) 지원

## Overview

이 프로젝트는 **개인 사용 목적의 iPhone 및 Android(갤럭시) 백업 기반 포렌식 복구 툴**을 **MCP (Model Context Protocol) Tool**로 개발하는 것을 목표로 한다.

**주요 목적:**
- 오래전에 삭제된 사진·영상, 카카오톡 전송 미디어, 다운로드 파일 등의 **최대 복구**
- **iPhone 로컬 암호화 백업** 또는 **Android ADB 백업**을 입력으로 사용
- 백업 내부의 모든 AppDomain/MediaDomain 또는 Android 앱 데이터를 스캔
- 자동 분류 + 타임라인 정리 + Export 기능
- **Cursor Agent가 자동으로 개발할 수 있도록 구조화된 MCP Tool**

**지원 플랫폼:**
- ✅ iPhone (iOS 백업)
- ✅ Android / Galaxy (ADB 백업, Samsung Smart Switch)

---

## Goals

### 1. 복구 대상 범위

#### 1.1 사진앱 (Camera Roll, MediaDomain 전수)
- `.JPG`, `.JPEG`, `.PNG`, `.HEIC`, `.HEIF`
- `.MP4`, `.MOV` (비디오)
- **Live Photo** 영상 (IMG + MOV 쌍 병합)
- 삭제된 미디어 파일 (백업에 남아있는 경우)

#### 1.2 카카오톡 앱 데이터
- **송수신 미디어**
  - 사진/영상 파일
  - 음성 메시지
  - 파일 전송
- **캐시 파일**
  - 썸네일 이미지
  - 임시 미디어
- **ChatStorage.sqlite DB 분석**
  - 메시지 타임스탬프 매칭
  - 대화방 정보 추출
  - 파일명/경로 매핑

#### 1.3 Safari / Chrome 다운로드 파일
- Safari: `AppDomain-com.apple.mobilesafari/`
- Chrome: `AppDomain-com.google.chrome.ios/`
- 다운로드된 이미지/비디오/문서

#### 1.4 Files 앱 로컬 저장소
- `AppDomain-com.apple.DocumentsApp/`
- 사용자가 저장한 모든 파일

#### 1.5 기타 미디어 가능성 있는 앱 도메인
- Instagram, WhatsApp 등 소셜 미디어 앱 (선택적)
- 메신저 앱의 미디어 캐시

### 2. 중복 제거

#### 2.1 SHA256 해시 기준
- 모든 파일에 대해 SHA256 해시 계산
- 동일 해시 = 동일 파일로 간주

#### 2.2 통합 규칙
- 파일 크기 동일 + 해시 동일 → 통합
- 중복 항목 중 **가장 고해상도/최신 메타데이터** 유지
- 나머지는 중복 목록에 기록

### 3. 메타데이터 복구

#### 3.1 촬영일자 (datetimeOriginal)
- **EXIF 데이터**에서 추출 (JPEG, HEIC)
- **QuickTime Tags**에서 추출 (MOV, MP4)
- Fallback: 파일 생성/수정 시간

#### 3.2 수정일자
- 파일 시스템 메타데이터
- EXIF 수정일

#### 3.3 카카오톡 메시지 DB 매칭
- `ChatStorage.sqlite` 분석
- 파일 경로/파일명으로 메시지 매칭
- **수신/전송 시간 복원**
- 대화방명 추출

#### 3.4 iOS 메타/EXIF/QuickTime 매핑
- 모든 메타데이터를 통합 JSON 형식으로 저장
- 타임라인 정렬에 활용

### 4. 완전 오프라인 처리

- 모든 분석·파일 복원 과정은 **로컬에서 수행**
- 데이터 외부 전송 없음
- 네트워크 연결 불필요

---

## Input Requirements

### 지원 백업 형식

#### 1. iPhone 로컬 암호화 백업

**경로 예시:**
```
~/Library/Application Support/MobileSync/Backup/<UDID>/
```

**백업 구조:**
```
Backup/
├── Manifest.db          # 파일 매핑용 SQLite DB
├── Manifest.plist       # 백업 메타데이터
├── Status.plist         # 백업 상태
├── Info.plist           # 기기 정보
└── [40자리 해시 파일들]  # 실제 백업 파일들
    ├── 3d0d7e5fb2ce288813306e4d4636395e047a3d28
    ├── 3d0d7e5fb2ce288813306e4d4636395e047a3d29
    └── ...
```

**Manifest.db 구조:**
```sql
-- Files 테이블
CREATE TABLE Files (
    fileID TEXT PRIMARY KEY,      -- 40자리 해시
    domain TEXT,                  -- 예: "MediaDomain", "AppDomain-com.kakao.talk"
    relativePath TEXT,            -- 상대 경로
    flags INTEGER,                -- 파일 속성
    file INTEGER                 -- 파일 존재 여부
);

-- 주요 Domain 예시:
-- MediaDomain
-- CameraRollDomain
-- AppDomain-com.kakao.talk
-- AppDomain-com.apple.mobilesafari
-- AppDomain-com.google.chrome.ios
-- AppDomain-com.apple.DocumentsApp
```

**백업 암호:**
- Finder에서 암호화 백업 생성 시 설정한 암호
- **주의**: 툴 내부에서 암호 복호화 기능 **불필요**
- Finder가 이미 복호화된 상태로 파일 제공
- 또는 사용자가 이미 복호화된 백업 폴더 제공

#### 2. Android ADB 백업 (.ab 파일)

**백업 생성 방법:**
```bash
adb backup -apk -shared -all -f backup.ab
# 또는 특정 앱만
adb backup com.kakao.talk -f kakaotalk.ab
```

**백업 구조:**
- **Android Backup Format (.ab 파일)**
  - 헤더: "ANDROID BACKUP\n" + 버전(1 또는 2) + 압축 여부(0 또는 1) + 앱 패키지명
  - 본문: Java.util.zip.Deflater로 압축된 tar 아카이브
- **압축 해제 후 구조:**
```
backup/
├── apps/
│   └── com.kakao.talk/
│       ├── a/          # 앱 데이터
│       ├── f/          # 파일
│       └── _manifest   # 매니페스트
├── shared/
│   └── 0/
│       ├── DCIM/
│       │   └── Camera/  # 카메라 사진
│       ├── Pictures/    # 사진
│       ├── Download/    # 다운로드
│       └── Android/
│           └── data/
│               └── com.kakao.talk/  # 카카오톡 미디어
└── _manifest
```

**주요 경로:**
- 카메라: `/shared/0/DCIM/Camera/`
- 사진: `/shared/0/Pictures/`
- 다운로드: `/shared/0/Download/`
- 카카오톡 앱 데이터: `/apps/com.kakao.talk/a/`
- 카카오톡 미디어: `/shared/0/Android/data/com.kakao.talk/`

**백업 암호:**
- ADB 백업 생성 시 설정한 암호 (선택적)
- 암호화된 경우 복호화 필요 (AES-256)
- 또는 사용자가 이미 복호화된 백업 제공

#### 3. Samsung Smart Switch 백업

**백업 구조:**
```
SmartSwitchBackup/
├── [기기명]/
│   ├── Media/
│   │   ├── Camera/
│   │   ├── Pictures/
│   │   └── Videos/
│   ├── Apps/
│   │   └── com.kakao.talk/
│   └── Download/
```

**특징:**
- 폴더 구조로 직접 저장
- 별도 압축/암호화 없음 (일반적으로)
- 경로가 명확하여 파싱 용이

---

## Output

### Export 폴더 구조 (권장)

```
/Exports/
├── Photos/
│   └── YYYY/
│       └── MM/
│           ├── IMG_20240101_120000.jpg
│           ├── IMG_20240101_120000.mov  (Live Photo)
│           └── ...
├── KakaoTalk/
│   └── [대화방명]/
│       ├── photo_20240101_120000.jpg
│       ├── video_20240101_130000.mp4
│       └── ...
├── Downloads/
│   ├── Safari/
│   │   └── downloaded_file.jpg
│   └── Chrome/
│       └── downloaded_file.mp4
├── System/
│   └── [기타 시스템 파일]
├── index.json          # 전체 파일 인덱스
└── timeline.json       # 타임라인 기반 정렬 데이터
```

### 내보내기 포맷

#### 원본 파일
- 원본 파일 그대로 출력
- 파일명: 원본명 또는 타임스탬프 기반 이름

#### 메타데이터 JSON
```json
{
  "fileID": "3d0d7e5fb2ce288813306e4d4636395e047a3d28",
  "originalPath": "MediaDomain/Photos/IMG_0001.JPG",
  "exportPath": "Photos/2024/01/IMG_20240101_120000.jpg",
  "hash": "sha256:abc123...",
  "size": 2048576,
  "type": "image/jpeg",
  "metadata": {
    "datetimeOriginal": "2024-01-01T12:00:00Z",
    "datetimeModified": "2024-01-01T12:00:00Z",
    "exif": {
      "camera": "iPhone 14 Pro",
      "iso": 100,
      "focalLength": "26mm"
    },
    "source": "CameraRoll",
    "kakaoTalk": {
      "chatRoom": "친구들",
      "sentAt": "2024-01-01T12:05:00Z",
      "receivedAt": null
    }
  }
}
```

#### 타임라인 기반 영상/사진 정렬
```json
{
  "timeline": [
    {
      "date": "2024-01-01",
      "files": [
        {
          "path": "Photos/2024/01/IMG_20240101_120000.jpg",
          "time": "12:00:00",
          "type": "photo"
        }
      ]
    }
  ]
}
```

---

## MCP Tool Architecture

### 1. MCP Server (Node.js 기반 권장)

#### 실행 환경
- **Cursor 내부에서 실행**
- Agent가 직접 호출 가능
- 파일 읽기/파싱/해시 생성/폴더 생성/Export 수행

#### 기술 스택
```json
{
  "runtime": "Node.js 18+",
  "language": "TypeScript",
  "mcp": "@modelcontextprotocol/sdk",
  "dependencies": {
    "sqlite3": "^5.1.6",
    "exif-parser": "^0.1.12",
    "sharp": "^0.32.6",
    "crypto": "built-in",
    "fs-extra": "^11.1.1",
    "path": "built-in",
    "tar": "^6.1.15",
    "zlib": "built-in",
    "pako": "^2.1.0"
  }
}
```

**추가 의존성 설명:**
- `tar`: Android 백업의 tar 아카이브 추출
- `zlib`: 압축 해제 (필요한 경우)
- `pako`: Java.util.zip.Deflater 압축 해제 (Android 백업용)

### 2. Key Components

#### (A) Backup Type Detector

**기능:**
- 백업 형식 자동 감지 (iPhone vs Android)
- 백업 경로/파일 검증
- 플랫폼별 파서 라우팅

**구현 요구사항:**
```typescript
enum BackupType {
  IPHONE = 'iphone',
  ANDROID_ADB = 'android_adb',
  ANDROID_SMART_SWITCH = 'android_smart_switch'
}

interface BackupInfo {
  type: BackupType;
  path: string;
  isValid: boolean;
  metadata?: any;
}

class BackupDetector {
  async detectBackupType(backupPath: string): Promise<BackupInfo>
  async validateBackup(backupPath: string, type: BackupType): Promise<boolean>
}
```

#### (B) iPhone Manifest Parser

**기능:**
- SQLite로 `Manifest.db` 읽기
- `fileID` → 실제 파일 조합
- `domain`/`path` 정보 로드
- MediaDomain, CameraRollDomain, AppDomain 매핑

**구현 요구사항:**
```typescript
interface ManifestEntry {
  fileID: string;        // 40자리 해시
  domain: string;        // "MediaDomain", "AppDomain-com.kakao.talk" 등
  relativePath: string;  // "Photos/IMG_0001.JPG"
  flags: number;
  file: number;
}

class iPhoneManifestParser {
  async loadManifest(backupPath: string): Promise<ManifestEntry[]>
  async getFilesByDomain(domain: string): Promise<ManifestEntry[]>
  async resolveFileID(fileID: string): Promise<string>  // 실제 파일 경로 반환
  async getFileContent(fileID: string): Promise<Buffer>
}
```

#### (C) Android Backup Parser

**기능:**
- ADB 백업 (.ab 파일) 파싱
- 헤더 읽기 및 압축 해제
- tar 아카이브 추출
- 앱별 데이터 구조 파싱

**구현 요구사항:**
```typescript
interface AndroidBackupHeader {
  magic: string;        // "ANDROID BACKUP\n"
  version: number;      // 1 or 2
  compressed: number;   // 0 or 1
  encryption: string;   // "none" or "AES-256"
}

interface AndroidFileEntry {
  path: string;         // "/shared/0/DCIM/Camera/IMG_001.jpg"
  size: number;
  type: 'file' | 'directory';
  appPackage?: string; // 앱 데이터인 경우
}

class AndroidBackupParser {
  async parseABFile(abFilePath: string, password?: string): Promise<string>  // 압축 해제 경로 반환
  async extractTarArchive(tarPath: string, outputPath: string): Promise<void>
  async listFiles(backupPath: string): Promise<AndroidFileEntry[]>
  async getFileContent(filePath: string): Promise<Buffer>
}
```

#### (B) Photos Parser

**기능:**
- MediaDomain 내부 파일 식별
- `.JPG`, `.JPEG`, `.PNG`, `.HEIC`, `.MP4`, `.MOV` 처리
- EXIF 또는 QuickTime Tags 추출
- **Live Photo 구성 파일(IMG + MOV) 병합**

**구현 요구사항:**
```typescript
interface PhotoMetadata {
  datetimeOriginal: Date | null;
  datetimeModified: Date | null;
  camera?: string;
  iso?: number;
  focalLength?: string;
  width?: number;
  height?: number;
  isLivePhoto: boolean;
  livePhotoVideoPath?: string;
}

class PhotosParser {
  async parsePhoto(filePath: string, fileID: string): Promise<PhotoMetadata>
  async extractEXIF(buffer: Buffer): Promise<PhotoMetadata>
  async extractQuickTimeTags(buffer: Buffer): Promise<PhotoMetadata>
  async findLivePhotoPair(photoPath: string): Promise<string | null>
  async mergeLivePhoto(photoPath: string, videoPath: string): Promise<Buffer>
}
```

#### (D) KakaoTalk Parser

**iPhone 대상 경로:**
```
AppDomain-com.kakao.talk/
├── Documents/
│   └── [미디어 파일들]
├── Library/
│   ├── Application Support/
│   │   └── [앱 데이터]
│   └── Caches/
│       └── [캐시/썸네일]
└── ChatStorage.sqlite  # 메시지 DB
```

**Android 대상 경로:**
```
/apps/com.kakao.talk/a/          # 앱 데이터
/shared/0/Android/data/com.kakao.talk/  # 미디어 파일
```

**기능:**
- 전송·수신 사진/영상 탐색
- `ChatStorage.sqlite` (iPhone) 또는 `KakaoTalk.db` (Android) 메시지 DB 탐색
- 파일명/타임스탬프 기반 매칭
- 캐시 썸네일도 모두 복구
- 대화방명 기준 폴더로 Export
- **플랫폼별 경로 자동 감지**

**구현 요구사항:**
```typescript
interface KakaoTalkMessage {
  messageId: number;
  chatRoom: string;
  sender: string;
  content: string;
  timestamp: Date;
  attachments: Array<{
    type: 'photo' | 'video' | 'file';
    path: string;
    fileID?: string;
  }>;
}

class KakaoTalkParser {
  async findKakaoTalkPath(backupPath: string, backupType: BackupType): Promise<string>
  async parseChatStorage(dbPath: string, backupType: BackupType): Promise<KakaoTalkMessage[]>
  async findMediaFiles(backupPath: string, backupType: BackupType): Promise<string[]>
  async matchFileToMessage(filePath: string, messages: KakaoTalkMessage[]): Promise<KakaoTalkMessage | null>
  async extractThumbnails(cachePath: string): Promise<string[]>
  async groupByChatRoom(files: string[]): Promise<Map<string, string[]>>
}
```

#### (E) Downloads Parser

**iPhone 경로:**
- Safari: `AppDomain-com.apple.mobilesafari/Library/Safari/Downloads/`
- Chrome: `AppDomain-com.google.chrome.ios/Library/Application Support/Downloads/`
- Files 앱: `AppDomain-com.apple.DocumentsApp/Documents/`

**Android 경로:**
- 다운로드: `/shared/0/Download/`
- Chrome: `/shared/0/Android/data/com.android.chrome/files/Download/`
- Samsung Internet: `/shared/0/Download/`

**구현 요구사항:**
```typescript
class DownloadsParser {
  async parseDownloads(backupPath: string, backupType: BackupType): Promise<string[]>
  async parseSafariDownloads(domainPath: string): Promise<string[]>
  async parseChromeDownloads(backupPath: string, backupType: BackupType): Promise<string[]>
  async parseAndroidDownloads(backupPath: string): Promise<string[]>
  async categorizeDownload(filePath: string): Promise<'image' | 'video' | 'document' | 'other'>
}
```

#### (F) Metadata Engine

**기능:**
- EXIF/QuickTime → `datetimeOriginal` 추출
- Fallback: 파일 생성/수정 시간
- 카톡 DB 매칭 시 "대화방/메시지 시간" 복원
- iOS/Android 메타/EXIF/QuickTime 매핑
- **플랫폼 무관 통합 메타데이터**

**구현 요구사항:**
```typescript
interface UnifiedMetadata {
  datetimeOriginal: Date | null;
  datetimeModified: Date | null;
  source: 'CameraRoll' | 'KakaoTalk' | 'Safari' | 'Chrome' | 'Files' | 'Download' | 'Other';
  platform: 'ios' | 'android';
  exif?: Record<string, any>;
  quickTime?: Record<string, any>;
  android?: Record<string, any>;  // Android 특정 메타데이터
  kakaoTalk?: {
    chatRoom: string;
    sentAt?: Date;
    receivedAt?: Date;
  };
}

class MetadataEngine {
  async extractMetadata(filePath: string, backupType: BackupType): Promise<UnifiedMetadata>
  async enrichWithKakaoTalk(metadata: UnifiedMetadata, message: KakaoTalkMessage): Promise<UnifiedMetadata>
  async normalizeTimestamp(date: Date | string | number | null): Date | null
}
```

#### (F) Dedup Engine

**기능:**
- SHA256 기준 중복 제거
- 동일 파일 제거 후 가장 고해상도/최신 메타 유지

**구현 요구사항:**
```typescript
interface FileRecord {
  fileID: string;
  hash: string;
  size: number;
  path: string;
  metadata: UnifiedMetadata;
  resolution?: { width: number; height: number };
}

class DedupEngine {
  async calculateHash(filePath: string): Promise<string>
  async findDuplicates(files: FileRecord[]): Promise<Map<string, FileRecord[]>>
  async selectBestFile(duplicates: FileRecord[]): Promise<FileRecord>
  async removeDuplicates(files: FileRecord[]): Promise<FileRecord[]>
}
```

#### (G) Export Engine

**기능:**
- 모든 결과물을 구조화된 폴더에 저장
- `index.json` + `timeline.json` 생성

**구현 요구사항:**
```typescript
interface ExportOptions {
  outputPath: string;
  organizeByDate: boolean;
  organizeBySource: boolean;
  preserveOriginalNames: boolean;
  generateTimeline: boolean;
}

class ExportEngine {
  async exportFiles(files: FileRecord[], options: ExportOptions): Promise<void>
  async createFolderStructure(outputPath: string, files: FileRecord[]): Promise<void>
  async generateIndex(files: FileRecord[]): Promise<void>
  async generateTimeline(files: FileRecord[]): Promise<void>
  async copyFile(source: string, destination: string): Promise<void>
}
```

---

## MCP Commands

### 1. `media.scan`

**입력:**
```typescript
{
  backupPath: string;  // 백업 폴더 경로 또는 .ab 파일 경로
  backupType?: 'auto' | 'iphone' | 'android_adb' | 'android_smart_switch';  // 자동 감지 또는 수동 지정
  password?: string;  // Android 백업 암호 (필요한 경우)
  options?: {
    domains?: string[];  // iPhone: 특정 도메인만 스캔
    apps?: string[];  // Android: 특정 앱만 스캔
    fileTypes?: string[];  // 특정 파일 타입만 스캔 (선택적)
  };
}
```

**출력:**
```typescript
{
  totalFiles: number;
  bySource: {
    cameraRoll: number;
    kakaoTalk: number;
    safari: number;
    chrome: number;
    files: number;
    other: number;
  };
  byType: {
    photos: number;
    videos: number;
    other: number;
  };
  scanTime: number;  // 밀리초
  errors: Array<{
    fileID: string;
    error: string;
  }>;
}
```

**기능:**
- 백업 경로에서 모든 미디어 파일 스캔
- 출처별 카운트
- 파일 타입별 카운트
- 에러 로그

### 2. `media.export`

**입력:**
```typescript
{
  backupPath: string;
  outputPath: string;
  options?: {
    organizeByDate?: boolean;  // 날짜별 폴더 구조
    organizeBySource?: boolean;  // 출처별 폴더 구조
    deduplicate?: boolean;  // 중복 제거
    generateTimeline?: boolean;  // 타임라인 JSON 생성
    includeMetadata?: boolean;  // 메타데이터 JSON 포함
  };
}
```

**출력:**
```typescript
{
  exportedFiles: number;
  failedFiles: number;
  totalSize: number;  // 바이트
  exportTime: number;  // 밀리초
  outputPath: string;
  indexPath: string;  // index.json 경로
  timelinePath?: string;  // timeline.json 경로 (옵션)
  errors: Array<{
    fileID: string;
    error: string;
  }>;
}
```

**기능:**
- 스캔된 파일들을 Export 폴더에 복사
- 폴더 구조 생성
- 메타데이터 JSON 생성
- 타임라인 JSON 생성 (옵션)

### 3. `media.timeline`

**입력:**
```typescript
{
  backupPath: string;
  options?: {
    startDate?: string;  // ISO 8601
    endDate?: string;  // ISO 8601
    source?: string;  // 특정 출처만
  };
}
```

**출력:**
```typescript
{
  timeline: Array<{
    date: string;  // YYYY-MM-DD
    files: Array<{
      fileID: string;
      path: string;
      time: string;  // HH:MM:SS
      type: 'photo' | 'video' | 'other';
      source: string;
      metadata: UnifiedMetadata;
    }>;
  }>;
  totalFiles: number;
}
```

**기능:**
- 날짜별 정렬된 모든 사진·영상
- 커서 패널에서 확인 가능
- 필터링 옵션

---

## Agent Prompt Rules

커서 Agent에게 아래 규칙으로 개발 요구:

### 1. Node.js 기반 MCP 서버 생성
- `@modelcontextprotocol/sdk` 사용
- TypeScript로 작성
- `package.json` 설정
- MCP 서버 초기화 코드

### 2. 백업 타입 감지 및 파서 구현
- 백업 형식 자동 감지 (iPhone vs Android)
- iPhone: Manifest.db 파서 (`sqlite3` 라이브러리)
  - `Files` 테이블 읽기
  - `fileID` → 실제 파일 경로 매핑
  - Domain별 필터링 기능
- Android: ADB 백업 파서
  - .ab 파일 헤더 파싱
  - 압축 해제 (Java.util.zip.Deflater)
  - tar 아카이브 추출
  - 파일 시스템 구조 파싱

### 3. 사진/영상 탐색 → 카톡 → 다운로드 순서로 모듈화
- 각 파서를 독립적인 모듈로 구현
- 인터페이스 정의 후 구현
- 단위 테스트 작성

### 4. 테스트용 샘플 백업 구조 자동 생성
- Mock `Manifest.db` 생성
- 샘플 파일들 생성
- 테스트 스크립트 작성

### 5. 내보내기 엔진 구현
- 폴더 구조 생성
- 파일 복사
- JSON 메타데이터 생성
- 타임라인 생성

### 6. 모든 단계에서 로그 남기기
- 진행 상황 로그
- 에러 로그
- 성능 메트릭 로그

### 7. CPU 부하 줄이기 위한 스트리밍 방식 해시 사용
- `crypto.createHash()` 스트리밍 모드 사용
- 대용량 파일 처리 시 메모리 효율성 고려
- 비동기 처리

### 8. iOS 백업 암호 복호화는 Finder가 해결하므로 직접 복호화 기능 없음
- 암호화된 백업 파일 직접 처리하지 않음
- 사용자가 이미 복호화된 백업 제공 가정
- 또는 Finder를 통해 복호화된 백업 사용

---

## Development Order

### STEP 1: MCP 프로젝트 생성

**작업:**
- [ ] `package.json` 생성
- [ ] TypeScript 설정 (`tsconfig.json`)
- [ ] `server.ts` (MCP 서버 메인 파일)
- [ ] 기본 MCP 핸들러 구조
- [ ] Manifest parser 기본 구조

**파일 구조:**
```
backup/
├── package.json
├── tsconfig.json
├── src/
│   ├── server.ts
│   ├── parsers/
│   │   └── manifest.ts
│   └── types/
│       └── index.ts
└── README.md
```

### STEP 2: Manifest.db 파서 구현

**작업:**
- [ ] `sqlite3` 연결
- [ ] `Files` 테이블 쿼리
- [ ] `domain` / `relativePath` 로드
- [ ] `fileID` 매핑 테이블 생성
- [ ] 실제 파일 읽기 함수 구현
- [ ] 단위 테스트 작성

**핵심 함수:**
```typescript
async function loadManifest(backupPath: string): Promise<ManifestEntry[]>
async function resolveFileID(backupPath: string, fileID: string): Promise<Buffer>
```

### STEP 3: MediaDomain 전체 스캔

**작업:**
- [ ] MediaDomain 파일 필터링
- [ ] 사진/영상 분류 (확장자 기반)
- [ ] EXIF 추출기 추가 (`exif-parser`)
- [ ] QuickTime 태그 추출
- [ ] Live Photo 쌍 찾기
- [ ] 메타데이터 통합

**핵심 함수:**
```typescript
async function scanMediaDomain(backupPath: string): Promise<PhotoMetadata[]>
async function extractEXIF(buffer: Buffer): Promise<PhotoMetadata>
```

### STEP 4: 카카오톡 파서

**작업:**
- [ ] `AppDomain-com.kakao.talk` 경로 찾기
- [ ] `ChatStorage.sqlite` DB 파싱
- [ ] 메시지 테이블 읽기
- [ ] 파일 추출 → DB 매칭
- [ ] 대화방 그룹화
- [ ] 썸네일 추출

**핵심 함수:**
```typescript
async function parseKakaoTalk(backupPath: string): Promise<KakaoTalkMedia[]>
async function parseChatStorage(dbPath: string): Promise<KakaoTalkMessage[]>
```

### STEP 5: 다운로드 파서

**작업:**
- [ ] Safari 다운로드 폴더 스캔
- [ ] Chrome 다운로드 폴더 스캔
- [ ] Files 앱 Documents 폴더 스캔
- [ ] 파일 타입 분류
- [ ] 메타데이터 추출

**핵심 함수:**
```typescript
async function parseDownloads(backupPath: string): Promise<DownloadFile[]>
```

### STEP 6: Dedup + Timeline 엔진

**작업:**
- [ ] SHA256 해시 계산 (스트리밍)
- [ ] 중복 파일 찾기
- [ ] 최적 파일 선택 로직 (해상도/날짜 기준)
- [ ] 타임라인 생성 (날짜별 정렬)
- [ ] 타임라인 JSON 생성

**핵심 함수:**
```typescript
async function deduplicate(files: FileRecord[]): Promise<FileRecord[]>
async function generateTimeline(files: FileRecord[]): Promise<Timeline>
```

### STEP 7: MCP 명령(API) 구현

**작업:**
- [ ] `media.scan` 핸들러 구현
- [ ] `media.export` 핸들러 구현
- [ ] `media.timeline` 핸들러 구현
- [ ] 에러 처리
- [ ] 진행 상황 리포트

**핵심 코드:**
```typescript
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: 'media.scan',
        description: 'Scan iPhone backup for media files',
        inputSchema: { ... }
      },
      {
        name: 'media.export',
        description: 'Export scanned media files',
        inputSchema: { ... }
      },
      {
        name: 'media.timeline',
        description: 'Generate timeline of media files',
        inputSchema: { ... }
      }
    ]
  };
});
```

### STEP 8: Export 엔진

**작업:**
- [ ] 폴더 구조 생성 (날짜별/출처별)
- [ ] 파일 복사
- [ ] 파일명 정규화 (타임스탬프 기반)
- [ ] `index.json` 생성
- [ ] `timeline.json` 생성
- [ ] 메타데이터 JSON 생성

**핵심 함수:**
```typescript
async function exportFiles(files: FileRecord[], options: ExportOptions): Promise<void>
async function createFolderStructure(outputPath: string, files: FileRecord[]): Promise<void>
```

---

## Implementation Details

### 파일 해시 계산 (스트리밍)

```typescript
import { createHash } from 'crypto';
import { createReadStream } from 'fs';

async function calculateSHA256(filePath: string): Promise<string> {
  return new Promise((resolve, reject) => {
    const hash = createHash('sha256');
    const stream = createReadStream(filePath);
    
    stream.on('data', (chunk) => {
      hash.update(chunk);
    });
    
    stream.on('end', () => {
      resolve(hash.digest('hex'));
    });
    
    stream.on('error', reject);
  });
}
```

### EXIF 추출

```typescript
import ExifParser from 'exif-parser';

function extractEXIF(buffer: Buffer): PhotoMetadata {
  const parser = ExifParser.create(buffer);
  const result = parser.parse();
  
  return {
    datetimeOriginal: result.tags?.DateTimeOriginal 
      ? new Date(result.tags.DateTimeOriginal * 1000)
      : null,
    camera: result.tags?.Make + ' ' + result.tags?.Model,
    iso: result.tags?.ISO,
    focalLength: result.tags?.FocalLength?.toString(),
    width: result.imageSize?.width,
    height: result.imageSize?.height,
  };
}
```

### SQLite 쿼리

```typescript
import { Database } from 'sqlite3';

async function loadManifestEntries(backupPath: string): Promise<ManifestEntry[]> {
  const dbPath = path.join(backupPath, 'Manifest.db');
  const db = new Database(dbPath);
  
  return new Promise((resolve, reject) => {
    db.all(
      'SELECT fileID, domain, relativePath, flags, file FROM Files',
      (err, rows) => {
        if (err) reject(err);
        else resolve(rows as ManifestEntry[]);
        db.close();
      }
    );
  });
}
```

### 파일 ID → 실제 파일 경로 (iPhone)

```typescript
function resolveFileID(backupPath: string, fileID: string): string {
  // fileID는 40자리 해시
  // 실제 파일은 첫 2자리로 폴더가 나뉨
  const folder = fileID.substring(0, 2);
  return path.join(backupPath, folder, fileID);
}
```

### Android ADB 백업 파싱

```typescript
import { createReadStream, createWriteStream } from 'fs';
import { inflateRaw } from 'zlib';
import { extract } from 'tar';

interface AndroidBackupHeader {
  magic: string;        // "ANDROID BACKUP\n"
  version: number;      // 1 or 2
  compressed: number;   // 0 or 1
  encryption: string;   // "none" or "AES-256"
}

async function parseABFile(abFilePath: string, password?: string): Promise<string> {
  const stream = createReadStream(abFilePath);
  const header = await readHeader(stream);
  
  // 암호화 확인
  if (header.encryption !== 'none' && !password) {
    throw new Error('Backup is encrypted. Password required.');
  }
  
  // 압축 해제 경로
  const outputPath = path.join(os.tmpdir(), `android_backup_${Date.now()}`);
  await fs.ensureDir(outputPath);
  
  // 압축 해제
  if (header.compressed === 1) {
    const deflatedStream = stream.pipe(inflateRaw());
    await extractTar(deflatedStream, outputPath);
  } else {
    await extractTar(stream, outputPath);
  }
  
  return outputPath;
}

async function readHeader(stream: Readable): Promise<AndroidBackupHeader> {
  return new Promise((resolve, reject) => {
    let buffer = Buffer.alloc(0);
    let headerRead = false;
    
    stream.on('data', (chunk) => {
      buffer = Buffer.concat([buffer, chunk]);
      
      if (!headerRead && buffer.length >= 24) {
        const magic = buffer.toString('utf8', 0, 15);
        const version = buffer.readUInt8(15);
        const compressed = buffer.readUInt8(16);
        const encryption = buffer.toString('utf8', 17, 24).trim();
        
        headerRead = true;
        resolve({ magic, version, compressed, encryption });
      }
    });
    
    stream.on('error', reject);
  });
}

async function extractTar(stream: Readable, outputPath: string): Promise<void> {
  return new Promise((resolve, reject) => {
    stream
      .pipe(extract({ cwd: outputPath }))
      .on('finish', resolve)
      .on('error', reject);
  });
}
```

### Android 파일 경로 매핑

```typescript
function mapAndroidPath(backupPath: string, relativePath: string): string {
  // Android 백업 구조:
  // /shared/0/DCIM/Camera/IMG_001.jpg
  // /apps/com.kakao.talk/a/databases/KakaoTalk.db
  
  if (relativePath.startsWith('/shared/')) {
    // 공유 저장소
    return path.join(backupPath, relativePath);
  } else if (relativePath.startsWith('/apps/')) {
    // 앱 데이터
    return path.join(backupPath, relativePath);
  }
  
  return path.join(backupPath, relativePath);
}
```

---

## Testing Strategy

### 1. 단위 테스트

각 파서 모듈별로 테스트:
- Manifest Parser
- Photos Parser
- KakaoTalk Parser
- Downloads Parser
- Metadata Engine
- Dedup Engine
- Export Engine

### 2. 통합 테스트

전체 워크플로우 테스트:
- 백업 스캔 → Export → 타임라인 생성

### 3. 샘플 데이터

테스트용 샘플 백업 구조 생성:
- Mock Manifest.db
- 샘플 이미지/비디오 파일
- Mock ChatStorage.sqlite

---

## Performance Considerations

### 1. 메모리 효율성
- 스트리밍 방식 파일 읽기
- 대용량 파일 처리 시 청크 단위 처리
- 불필요한 데이터 즉시 해제

### 2. CPU 최적화
- 비동기 처리 (Promise.all)
- 해시 계산은 스트리밍으로
- SQLite 쿼리 최적화

### 3. I/O 최적화
- 파일 읽기 병렬 처리 (적절한 수준)
- Export 시 순차적 쓰기 (디스크 부하 고려)

---

## Error Handling

### 1. 파일 읽기 실패
- 파일이 존재하지 않을 경우
- 권한 문제
- 손상된 파일

### 2. DB 파싱 실패
- Manifest.db 손상
- ChatStorage.sqlite 손상
- 스키마 불일치

### 3. 메타데이터 추출 실패
- EXIF 없음
- 손상된 EXIF
- Fallback 처리

---

## Security & Privacy

### 1. 데이터 보호
- 모든 처리는 로컬에서만
- 외부 전송 없음
- 로그에 민감 정보 포함하지 않기

### 2. 권한 관리
- 읽기 전용 접근
- 원본 백업 수정하지 않기
- Export 폴더만 쓰기

---

## Final Notes

### 모든 분석은 오프라인/로컬 전용
- 네트워크 연결 불필요
- 외부 서비스 호출 없음

### 개인 데이터 보호
- 로그에 파일 내용 포함하지 않기
- 해시만 저장 (원본 데이터는 Export 시에만)

### 성능 우선 (대용량 백업 기준 설계)
- 수십 GB 백업도 처리 가능하도록
- 진행 상황 표시
- 중단/재개 기능 (선택적)

---

## Next Steps for Cursor Agent

1. **프로젝트 초기화**
   - `package.json` 생성
   - TypeScript 설정
   - MCP SDK 설치

2. **Manifest Parser 구현**
   - SQLite 연결
   - 기본 쿼리 구현

3. **Photos Parser 구현**
   - EXIF 추출
   - 메타데이터 통합

4. **카카오톡 Parser 구현**
   - ChatStorage.sqlite 파싱
   - 파일 매칭

5. **MCP 핸들러 구현**
   - `media.scan`
   - `media.export`
   - `media.timeline`

6. **테스트 및 디버깅**
   - 샘플 데이터로 테스트
   - 에러 처리 개선

이 사양서를 Cursor Agent에 제공하면, Agent가 단계별로 자동으로 개발을 진행할 수 있습니다.

