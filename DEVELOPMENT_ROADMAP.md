# 📋 Mobile Backup Extractor - 개발 로드맵
## iPhone & Android (Galaxy) 지원
## Sequential Thinking 기반 단계별 개발 계획

---

## 🎯 개발 전략 (Sequential Thinking)

### 핵심 원칙
1. **의존성 순서 고려**: 하위 모듈부터 상위 모듈로
2. **점진적 검증**: 각 pause마다 실행 가능 여부 확인
3. **독립적 모듈화**: 각 파서는 독립적으로 테스트 가능
4. **실행 가능성 우선**: 이론이 아닌 실제 동작하는 코드 작성

### 개발 흐름
```
기초 인프라 (PAUSE 1)
    ↓
핵심 파서 (PAUSE 2-4)
    ↓
최적화 엔진 (PAUSE 5)
    ↓
출력 엔진 (PAUSE 6)
    ↓
API 통합 (PAUSE 7)
    ↓
최종 검증 (PAUSE 8)
```

---

## 📦 PAUSE 1: 프로젝트 초기화 + 백업 타입 감지 + 파서 구현

### 🎯 목표
- MCP 서버 프로젝트 구조 생성
- TypeScript 환경 설정
- 백업 타입 자동 감지 (iPhone vs Android)
- iPhone Manifest.db 파서 구현 및 검증
- Android ADB 백업 파서 기본 구조 구현
- **실행 가능 여부**: ✅ 백업 타입 감지 및 기본 파싱 가능

### ✅ 체크리스트

#### 1.1 프로젝트 초기화
- [ ] `package.json` 생성
  - [ ] Node.js 18+ 명시
  - [ ] TypeScript 의존성 추가
  - [ ] `@modelcontextprotocol/sdk` 설치
  - [ ] `sqlite3` 설치
  - [ ] `fs-extra` 설치
  - [ ] `tar` 설치 (Android 백업용)
  - [ ] `pako` 설치 (Android 백업 압축 해제용)
  - [ ] 스크립트 설정 (build, start, test)
- [ ] `tsconfig.json` 생성
  - [ ] ES2020+ 타겟
  - [ ] 모듈 시스템 설정
  - [ ] 경로 별칭 설정 (선택적)
- [ ] `.gitignore` 생성
  - [ ] `node_modules/`
  - [ ] `dist/`
  - [ ] `.env` (선택적)

#### 1.2 기본 프로젝트 구조
- [ ] 디렉토리 구조 생성
  ```
  backup/
  ├── src/
  │   ├── server.ts          # MCP 서버 메인
  │   ├── detectors/
  │   │   └── backup-detector.ts  # 백업 타입 감지
  │   ├── parsers/
  │   │   ├── iphone/
  │   │   │   └── manifest.ts      # iPhone Manifest Parser
  │   │   └── android/
  │   │       └── adb-backup.ts   # Android ADB 백업 Parser
  │   ├── types/
  │   │   └── index.ts      # TypeScript 타입 정의
  │   └── utils/
  │       └── logger.ts      # 로깅 유틸리티
  ├── tests/
  │   └── fixtures/          # 테스트용 샘플 데이터
  ├── package.json
  ├── tsconfig.json
  └── README.md
  ```

#### 1.3 백업 타입 감지 구현
- [ ] TypeScript 인터페이스 정의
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
  ```
- [ ] `BackupDetector` 클래스 생성
- [ ] `detectBackupType(backupPath: string)` 구현
  - [ ] Manifest.db 존재 확인 → iPhone
  - [ ] .ab 파일 확장자 확인 → Android ADB
  - [ ] Smart Switch 폴더 구조 확인 → Android Smart Switch
  - [ ] BackupInfo 반환
- [ ] `validateBackup(backupPath: string, type: BackupType)` 구현
  - [ ] 각 타입별 필수 파일/구조 확인
  - [ ] 유효성 검증

#### 1.4 iPhone Manifest Parser 구현
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface ManifestEntry {
    fileID: string;
    domain: string;
    relativePath: string;
    flags: number;
    file: number;
  }
  ```
- [ ] `iPhoneManifestParser` 클래스 생성
- [ ] `loadManifest(backupPath: string)` 구현
  - [ ] SQLite 연결 (`sqlite3`)
  - [ ] `Files` 테이블 쿼리
  - [ ] 결과를 `ManifestEntry[]`로 변환
  - [ ] 에러 처리
- [ ] `getFilesByDomain(domain: string)` 구현
  - [ ] Domain 필터링 쿼리
- [ ] `resolveFileID(backupPath: string, fileID: string)` 구현
  - [ ] fileID → 실제 파일 경로 변환
  - [ ] 파일 존재 여부 확인
- [ ] `getFileContent(backupPath: string, fileID: string)` 구현
  - [ ] 파일 읽기 (Buffer 반환)
  - [ ] 에러 처리

#### 1.5 Android ADB 백업 Parser 기본 구현
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface AndroidBackupHeader {
    magic: string;
    version: number;
    compressed: number;
    encryption: string;
  }
  
  interface AndroidFileEntry {
    path: string;
    size: number;
    type: 'file' | 'directory';
    appPackage?: string;
  }
  ```
- [ ] `AndroidBackupParser` 클래스 생성
- [ ] `parseABFile(abFilePath: string, password?: string)` 구현
  - [ ] .ab 파일 헤더 읽기
  - [ ] 암호화 확인
  - [ ] 압축 해제 (Java.util.zip.Deflater)
  - [ ] tar 아카이브 추출
  - [ ] 임시 폴더에 압축 해제
  - [ ] 압축 해제 경로 반환
- [ ] `listFiles(backupPath: string)` 구현
  - [ ] 압축 해제된 백업 폴더 스캔
  - [ ] AndroidFileEntry[] 반환
- [ ] `getFileContent(filePath: string)` 구현
  - [ ] 파일 읽기 (Buffer 반환)
  - [ ] 에러 처리

#### 1.4 기본 MCP 서버 구조
- [ ] `server.ts` 생성
- [ ] MCP SDK 초기화
- [ ] 기본 핸들러 구조 (빈 구현)
- [ ] 서버 시작 로직

#### 1.5 테스트 및 검증
- [ ] 테스트용 샘플 Manifest.db 생성 (선택적)
- [ ] 단위 테스트 작성
  - [ ] `loadManifest` 테스트
  - [ ] `getFilesByDomain` 테스트
  - [ ] `resolveFileID` 테스트
- [ ] 실제 iPhone 백업으로 테스트 (가능한 경우)
- [ ] 로깅 추가 (진행 상황, 에러)

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. `npm install` 실행 → 성공
2. `npm run build` 실행 → TypeScript 컴파일 성공
3. 백업 타입 감지 테스트
   - iPhone 백업 경로 → `BackupType.IPHONE` 반환
   - Android .ab 파일 → `BackupType.ANDROID_ADB` 반환
4. iPhone 백업 테스트
   - `loadManifest()` 호출 → ManifestEntry[] 반환
   - `resolveFileID()` 호출 → 실제 파일 경로 반환
   - `getFileContent()` 호출 → Buffer 반환
5. Android 백업 테스트
   - `parseABFile()` 호출 → 압축 해제 경로 반환
   - `listFiles()` 호출 → AndroidFileEntry[] 반환
   - `getFileContent()` 호출 → Buffer 반환

**성공 기준:**
- ✅ 백업 타입 자동 감지 성공
- ✅ iPhone Manifest.db 읽기 성공
- ✅ Android .ab 파일 파싱 성공
- ✅ fileID/경로 → 파일 읽기 성공
- ✅ 에러 처리 동작

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 백업 타입 감지가 정확히 동작하는지 확인
- [ ] iPhone/Android 파서가 실제 백업에서 동작하는지 확인
- [ ] 모든 함수가 에러 없이 실행되는지 확인
- [ ] 로깅이 제대로 작동하는지 확인

---

## 📦 PAUSE 2: Photos Parser + 기본 메타데이터

### 🎯 목표
- MediaDomain 파일 스캔
- 사진/영상 파일 분류
- EXIF 메타데이터 추출
- QuickTime 태그 추출
- **실행 가능 여부**: ✅ 사진/영상 파일에서 메타데이터 추출 가능

### ✅ 체크리스트

#### 2.1 Photos Parser 기본 구조
- [ ] `src/parsers/photos.ts` 생성
- [ ] TypeScript 인터페이스 정의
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
  
  interface FileRecord {
    fileID: string;
    domain: string;
    relativePath: string;
    type: 'photo' | 'video' | 'other';
    metadata: PhotoMetadata;
    buffer?: Buffer;
  }
  ```

#### 2.2 파일 분류 로직
- [ ] `classifyFileType(relativePath: string)` 구현
  - [ ] 확장자 기반 분류 (.JPG, .JPEG, .PNG, .HEIC, .MP4, .MOV)
  - [ ] 'photo', 'video', 'other' 반환
- [ ] `isMediaFile(relativePath: string)` 구현
  - [ ] 미디어 파일 여부 확인

#### 2.3 EXIF 추출
- [ ] `exif-parser` 패키지 설치
- [ ] `extractEXIF(buffer: Buffer)` 구현
  - [ ] EXIF 파서 초기화
  - [ ] `datetimeOriginal` 추출
  - [ ] 카메라 정보 추출 (Make, Model)
  - [ ] ISO, FocalLength 추출
  - [ ] 이미지 크기 추출
  - [ ] 에러 처리 (EXIF 없음, 손상 등)
- [ ] Fallback 로직
  - [ ] EXIF 없을 경우 파일 시스템 메타데이터 사용

#### 2.4 QuickTime 태그 추출
- [ ] QuickTime 파일 분석 라이브러리 조사
  - [ ] `mp4box` 또는 유사 라이브러리
  - [ ] 또는 직접 파싱 (MOV/MP4 구조)
- [ ] `extractQuickTimeTags(buffer: Buffer)` 구현
  - [ ] QuickTime atom 구조 파싱
  - [ ] `creation_time` 추출
  - [ ] `modification_time` 추출
  - [ ] 비디오 메타데이터 추출
- [ ] 에러 처리

#### 2.5 Live Photo 감지
- [ ] `findLivePhotoPair(photoPath: string, manifest: ManifestEntry[])` 구현
  - [ ] 같은 디렉토리에서 동일 이름의 .MOV 파일 찾기
  - [ ] 파일명 패턴 매칭 (IMG_XXXX.JPG → IMG_XXXX.MOV)
- [ ] Live Photo 플래그 설정

#### 2.6 MediaDomain 스캔
- [ ] `scanMediaDomain(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] MediaDomain 필터링
  - [ ] 각 파일에 대해:
    - [ ] 파일 타입 분류
    - [ ] 파일 읽기
    - [ ] EXIF/QuickTime 추출
    - [ ] Live Photo 쌍 찾기
    - [ ] FileRecord 생성
  - [ ] 진행 상황 로깅
  - [ ] 에러 처리 (개별 파일 실패해도 계속 진행)

#### 2.7 테스트 및 검증
- [ ] 샘플 이미지 파일로 EXIF 추출 테스트
- [ ] 샘플 비디오 파일로 QuickTime 태그 추출 테스트
- [ ] 실제 백업의 MediaDomain으로 통합 테스트
- [ ] Live Photo 쌍 찾기 테스트
- [ ] 에러 케이스 테스트 (EXIF 없는 파일, 손상된 파일)

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. 샘플 JPEG 파일로 `extractEXIF()` 호출 → 메타데이터 반환
2. 샘플 MP4 파일로 `extractQuickTimeTags()` 호출 → 메타데이터 반환
3. 실제 백업의 MediaDomain으로 `scanMediaDomain()` 호출 → FileRecord[] 반환
4. Live Photo 쌍 찾기 동작 확인

**성공 기준:**
- ✅ EXIF 추출 성공 (최소한 datetimeOriginal)
- ✅ QuickTime 태그 추출 성공
- ✅ iPhone MediaDomain 스캔 완료
- ✅ Android Camera/Pictures 스캔 완료
- ✅ Live Photo 감지 동작 (iPhone만)

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 실제 백업에서 사진/영상 메타데이터 추출 성공
- [ ] 에러 처리 동작 확인
- [ ] 성능 확인 (대용량 파일 처리)

---

## 📦 PAUSE 3: KakaoTalk Parser

### 🎯 목표
- AppDomain-com.kakao.talk 경로 찾기
- ChatStorage.sqlite DB 파싱
- 메시지와 미디어 파일 매칭
- 대화방별 그룹화
- **실행 가능 여부**: ✅ 카카오톡 미디어 파일 추출 및 메시지 매칭 가능

### ✅ 체크리스트

#### 3.1 KakaoTalk Parser 기본 구조
- [ ] `src/parsers/kakaotalk.ts` 생성
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface KakaoTalkMessage {
    messageId: number;
    chatRoom: string;
    sender: string;
    content: string;
    timestamp: Date;
    attachments: Array<{
      type: 'photo' | 'video' | 'file' | 'audio';
      path: string;
      fileID?: string;
      originalName?: string;
    }>;
  }
  
  interface KakaoTalkMedia {
    fileID: string;
    relativePath: string;
    chatRoom: string;
    message?: KakaoTalkMessage;
    type: 'photo' | 'video' | 'file' | 'audio';
    metadata: PhotoMetadata;
  }
  ```

#### 3.2 카카오톡 도메인 찾기
- [ ] `findKakaoTalkDomain(manifest: ManifestEntry[])` 구현
  - [ ] `AppDomain-com.kakao.talk` 필터링
  - [ ] 도메인 경로 반환

#### 3.3 ChatStorage.sqlite 파싱
- [ ] `parseChatStorage(backupPath: string, domainPath: string)` 구현
  - [ ] ChatStorage.sqlite 파일 경로 찾기
  - [ ] SQLite 연결
  - [ ] 메시지 테이블 쿼리
    - [ ] 테이블 구조 분석 (ZCHAT, ZMESSAGE 등)
    - [ ] 메시지 ID, 대화방, 발신자, 내용, 타임스탬프 추출
    - [ ] 첨부 파일 정보 추출
  - [ ] KakaoTalkMessage[] 반환
  - [ ] 에러 처리

#### 3.4 미디어 파일 찾기
- [ ] `findMediaFiles(backupPath: string, domainPath: string, manifest: ManifestEntry[])` 구현
  - [ ] Documents/ 폴더 스캔
  - [ ] Library/Caches/ 폴더 스캔
  - [ ] 미디어 파일 확장자 필터링
  - [ ] fileID 매핑

#### 3.5 파일-메시지 매칭
- [ ] `matchFileToMessage(filePath: string, messages: KakaoTalkMessage[])` 구현
  - [ ] 파일명 기반 매칭
  - [ ] 타임스탬프 기반 매칭
  - [ ] 첨부 파일 경로 매칭
  - [ ] 가장 가까운 메시지 찾기
- [ ] `enrichWithKakaoTalk(media: FileRecord, message: KakaoTalkMessage)` 구현
  - [ ] 메타데이터에 카카오톡 정보 추가
  - [ ] 대화방명 추가
  - [ ] 전송/수신 시간 추가

#### 3.6 대화방별 그룹화
- [ ] `groupByChatRoom(mediaFiles: KakaoTalkMedia[])` 구현
  - [ ] 대화방명 기준으로 그룹화
  - [ ] Map<string, KakaoTalkMedia[]> 반환

#### 3.7 썸네일 추출
- [ ] `extractThumbnails(cachePath: string)` 구현
  - [ ] 캐시 폴더에서 썸네일 찾기
  - [ ] 썸네일도 미디어로 포함

#### 3.8 통합 스캔 함수
- [ ] `scanKakaoTalk(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] 도메인 찾기
  - [ ] ChatStorage 파싱
  - [ ] 미디어 파일 찾기
  - [ ] 파일-메시지 매칭
  - [ ] 대화방별 그룹화
  - [ ] KakaoTalkMedia[] 반환

#### 3.9 테스트 및 검증
- [ ] Mock ChatStorage.sqlite 생성 (선택적)
- [ ] 실제 백업의 카카오톡 도메인으로 테스트
- [ ] 메시지-파일 매칭 정확도 확인
- [ ] 대화방 그룹화 확인
- [ ] 에러 케이스 테스트 (DB 손상, 파일 없음 등)

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. 실제 백업에서 `findKakaoTalkDomain()` 호출 → 도메인 경로 반환
2. `parseChatStorage()` 호출 → KakaoTalkMessage[] 반환
3. `findMediaFiles()` 호출 → 미디어 파일 목록 반환
4. `matchFileToMessage()` 호출 → 메시지 매칭 확인
5. `groupByChatRoom()` 호출 → 대화방별 그룹화 확인

**성공 기준:**
- ✅ ChatStorage.sqlite 파싱 성공
- ✅ 미디어 파일 찾기 성공
- ✅ 파일-메시지 매칭 동작 (최소한 일부)
- ✅ 대화방별 그룹화 성공

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 실제 백업에서 카카오톡 미디어 추출 성공
- [ ] 메시지 매칭이 어느 정도 동작하는지 확인
- [ ] 성능 확인 (대용량 DB 처리)

---

## 📦 PAUSE 4: Downloads Parser + Metadata Engine 통합

### 🎯 목표
- Safari/Chrome/Files 앱 다운로드 파일 스캔
- 통합 메타데이터 엔진 구현
- 모든 파서의 메타데이터 통합
- **실행 가능 여부**: ✅ 모든 출처의 파일을 통합 메타데이터로 처리 가능

### ✅ 체크리스트

#### 4.1 Downloads Parser 구현
- [ ] `src/parsers/downloads.ts` 생성
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface DownloadFile {
    fileID: string;
    relativePath: string;
    source: 'Safari' | 'Chrome' | 'Files';
    type: 'image' | 'video' | 'document' | 'other';
    metadata: PhotoMetadata;
  }
  ```

#### 4.2 Safari 다운로드 파싱
- [ ] `parseSafariDownloads(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] `AppDomain-com.apple.mobilesafari` 찾기
  - [ ] `Library/Safari/Downloads/` 경로 스캔
  - [ ] 미디어 파일 필터링
  - [ ] DownloadFile[] 반환

#### 4.3 Chrome 다운로드 파싱
- [ ] `parseChromeDownloads(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] `AppDomain-com.google.chrome.ios` 찾기
  - [ ] `Library/Application Support/Downloads/` 경로 스캔
  - [ ] 미디어 파일 필터링
  - [ ] DownloadFile[] 반환

#### 4.4 Files 앱 파싱
- [ ] `parseFilesApp(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] `AppDomain-com.apple.DocumentsApp` 찾기
  - [ ] `Documents/` 폴더 스캔
  - [ ] 미디어 파일 필터링
  - [ ] DownloadFile[] 반환

#### 4.5 파일 타입 분류
- [ ] `categorizeDownload(filePath: string)` 구현
  - [ ] 확장자 기반 분류
  - [ ] 'image', 'video', 'document', 'other' 반환

#### 4.6 통합 다운로드 스캔
- [ ] `scanDownloads(backupPath: string, manifest: ManifestEntry[])` 구현
  - [ ] Safari, Chrome, Files 앱 모두 스캔
  - [ ] 결과 통합
  - [ ] DownloadFile[] 반환

#### 4.7 Metadata Engine 구현
- [ ] `src/engines/metadata.ts` 생성
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface UnifiedMetadata {
    datetimeOriginal: Date | null;
    datetimeModified: Date | null;
    source: 'CameraRoll' | 'KakaoTalk' | 'Safari' | 'Chrome' | 'Files' | 'Other';
    exif?: Record<string, any>;
    quickTime?: Record<string, any>;
    kakaoTalk?: {
      chatRoom: string;
      sentAt?: Date;
      receivedAt?: Date;
    };
    fileSize: number;
    mimeType?: string;
  }
  ```

#### 4.8 메타데이터 통합 함수
- [ ] `extractMetadata(fileRecord: FileRecord, source: string)` 구현
  - [ ] 출처별 메타데이터 추출
  - [ ] EXIF/QuickTime 통합
  - [ ] 카카오톡 정보 통합 (있는 경우)
  - [ ] UnifiedMetadata 반환
- [ ] `enrichWithKakaoTalk(metadata: UnifiedMetadata, message: KakaoTalkMessage)` 구현
  - [ ] 카카오톡 메시지 정보 추가
- [ ] `normalizeTimestamp(date: Date | string | number | null)` 구현
  - [ ] 다양한 형식의 날짜를 Date로 변환
  - [ ] null 처리

#### 4.9 모든 파서 통합
- [ ] `src/scanner.ts` 생성 (통합 스캐너)
- [ ] `scanAll(backupPath: string)` 구현
  - [ ] Manifest 로드
  - [ ] Photos Parser 실행
  - [ ] KakaoTalk Parser 실행
  - [ ] Downloads Parser 실행
  - [ ] 모든 결과를 FileRecord[]로 통합
  - [ ] Metadata Engine으로 메타데이터 통합
  - [ ] 진행 상황 로깅

#### 4.10 테스트 및 검증
- [ ] 각 다운로드 파서 개별 테스트
- [ ] Metadata Engine 통합 테스트
- [ ] 전체 스캔 통합 테스트
- [ ] 메타데이터 정확도 확인

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. `parseSafariDownloads()` 호출 → DownloadFile[] 반환
2. `parseChromeDownloads()` 호출 → DownloadFile[] 반환
3. `parseFilesApp()` 호출 → DownloadFile[] 반환
4. `extractMetadata()` 호출 → UnifiedMetadata 반환
5. `scanAll()` 호출 → 모든 출처의 파일 통합 스캔 성공

**성공 기준:**
- ✅ Safari/Chrome/Files 앱 다운로드 스캔 성공
- ✅ 통합 메타데이터 생성 성공
- ✅ 모든 파서 통합 동작
- ✅ 출처별 메타데이터 정확도 확인

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 모든 출처의 파일 스캔 성공
- [ ] 메타데이터 통합 정확도 확인
- [ ] 성능 확인 (전체 스캔 시간)

---

## 📦 PAUSE 5: Dedup Engine

### 🎯 목표
- SHA256 해시 계산 (스트리밍)
- 중복 파일 찾기
- 최적 파일 선택 로직
- **실행 가능 여부**: ✅ 중복 파일 제거 및 최적 파일 선택 가능

### ✅ 체크리스트

#### 5.1 Dedup Engine 기본 구조
- [ ] `src/engines/dedup.ts` 생성
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface FileRecord {
    fileID: string;
    hash: string;
    size: number;
    path: string;
    metadata: UnifiedMetadata;
    resolution?: { width: number; height: number };
    source: string;
  }
  
  interface DedupResult {
    uniqueFiles: FileRecord[];
    duplicates: Map<string, FileRecord[]>;
    removedCount: number;
  }
  ```

#### 5.2 SHA256 해시 계산 (스트리밍)
- [ ] `calculateHash(filePath: string)` 구현
  - [ ] `crypto.createHash('sha256')` 사용
  - [ ] `fs.createReadStream()` 스트리밍
  - [ ] 청크 단위 처리
  - [ ] Promise 반환
  - [ ] 에러 처리
- [ ] `calculateHashFromBuffer(buffer: Buffer)` 구현
  - [ ] 이미 메모리에 있는 버퍼용
  - [ ] 작은 파일용 최적화

#### 5.3 해시 계산 최적화
- [ ] 배치 처리 지원
  - [ ] 여러 파일 동시 해시 계산
  - [ ] `Promise.all()` 사용 (적절한 수준)
- [ ] 진행 상황 로깅
  - [ ] 해시 계산 진행률 표시

#### 5.4 중복 파일 찾기
- [ ] `findDuplicates(files: FileRecord[])` 구현
  - [ ] 해시 기준으로 그룹화
  - [ ] Map<string, FileRecord[]> 반환
  - [ ] 해시가 없는 파일은 해시 계산
- [ ] `groupByHash(files: FileRecord[])` 구현
  - [ ] 해시별 그룹 생성

#### 5.5 최적 파일 선택 로직
- [ ] `selectBestFile(duplicates: FileRecord[])` 구현
  - [ ] 우선순위:
    1. 해상도가 가장 높은 파일 (width * height)
    2. 메타데이터가 가장 풍부한 파일
    3. 가장 최신 날짜의 파일
    4. 원본 출처 우선 (CameraRoll > KakaoTalk > Downloads)
  - [ ] 최적 FileRecord 반환
- [ ] `compareFiles(file1: FileRecord, file2: FileRecord)` 구현
  - [ ] 파일 비교 로직
  - [ ] 점수 기반 선택

#### 5.6 중복 제거 실행
- [ ] `removeDuplicates(files: FileRecord[])` 구현
  - [ ] 중복 찾기
  - [ ] 각 그룹에서 최적 파일 선택
  - [ ] 중복 목록 기록
  - [ ] DedupResult 반환
- [ ] 중복 리포트 생성
  - [ ] 어떤 파일이 제거되었는지 기록
  - [ ] 중복 그룹 정보 저장

#### 5.7 성능 최적화
- [ ] 해시 계산 캐싱
  - [ ] 이미 계산된 해시 재사용
- [ ] 메모리 효율성
  - [ ] 대용량 파일 처리 시 스트리밍 필수
  - [ ] 불필요한 버퍼 해제

#### 5.8 테스트 및 검증
- [ ] 해시 계산 정확도 테스트
  - [ ] 동일 파일 → 동일 해시 확인
  - [ ] 다른 파일 → 다른 해시 확인
- [ ] 중복 찾기 테스트
  - [ ] 의도적으로 중복 파일 생성
  - [ ] 중복 감지 확인
- [ ] 최적 파일 선택 테스트
  - [ ] 다양한 해상도 파일로 테스트
  - [ ] 선택 로직 정확도 확인
- [ ] 성능 테스트
  - [ ] 대용량 파일 처리 시간 측정
  - [ ] 메모리 사용량 확인

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. 샘플 파일로 `calculateHash()` 호출 → SHA256 해시 반환
2. 중복 파일 세트로 `findDuplicates()` 호출 → 중복 그룹 반환
3. 다양한 해상도 파일로 `selectBestFile()` 호출 → 최적 파일 선택 확인
4. 실제 스캔 결과로 `removeDuplicates()` 호출 → 중복 제거 확인

**성공 기준:**
- ✅ SHA256 해시 계산 정확도 100%
- ✅ 중복 파일 정확히 감지
- ✅ 최적 파일 선택 로직 동작
- ✅ 대용량 파일도 스트리밍으로 처리 가능

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 실제 백업 데이터로 중복 제거 테스트
- [ ] 성능 확인 (해시 계산 시간)
- [ ] 메모리 사용량 확인

---

## 📦 PAUSE 6: Export Engine

### 🎯 목표
- 구조화된 폴더 생성
- 파일 복사
- 메타데이터 JSON 생성
- 타임라인 JSON 생성
- **실행 가능 여부**: ✅ 모든 파일을 구조화된 형태로 Export 가능

### ✅ 체크리스트

#### 6.1 Export Engine 기본 구조
- [ ] `src/engines/export.ts` 생성
- [ ] TypeScript 인터페이스 정의
  ```typescript
  interface ExportOptions {
    outputPath: string;
    organizeByDate: boolean;
    organizeBySource: boolean;
    preserveOriginalNames: boolean;
    generateTimeline: boolean;
    includeMetadata: boolean;
    deduplicate: boolean;
  }
  
  interface ExportResult {
    exportedFiles: number;
    failedFiles: number;
    totalSize: number;
    exportTime: number;
    outputPath: string;
    indexPath: string;
    timelinePath?: string;
    errors: Array<{ fileID: string; error: string }>;
  }
  ```

#### 6.2 폴더 구조 생성
- [ ] `createFolderStructure(outputPath: string, files: FileRecord[], options: ExportOptions)` 구현
  - [ ] 출력 경로 생성
  - [ ] 날짜별 폴더 생성 (YYYY/MM)
  - [ ] 출처별 폴더 생성 (Photos/, KakaoTalk/, Downloads/)
  - [ ] 대화방별 폴더 생성 (KakaoTalk/[대화방명]/)
  - [ ] `fs-extra` 사용

#### 6.3 파일명 정규화
- [ ] `normalizeFileName(file: FileRecord, options: ExportOptions)` 구현
  - [ ] 타임스탬프 기반 파일명 생성
    - [ ] 형식: `IMG_YYYYMMDD_HHMMSS.ext`
  - [ ] 원본 파일명 보존 옵션
  - [ ] 중복 파일명 처리 (번호 추가)
  - [ ] 특수 문자 제거/치환

#### 6.4 파일 복사
- [ ] `copyFile(source: string, destination: string)` 구현
  - [ ] `fs-extra.copyFile()` 사용
  - [ ] 진행 상황 로깅
  - [ ] 에러 처리
- [ ] `exportFiles(files: FileRecord[], options: ExportOptions)` 구현
  - [ ] 각 파일에 대해:
    - [ ] 목적지 경로 계산
    - [ ] 폴더 생성 (필요시)
    - [ ] 파일 복사
    - [ ] 성공/실패 기록
  - [ ] 배치 처리 (적절한 수준)
  - [ ] 진행 상황 리포트

#### 6.5 메타데이터 JSON 생성
- [ ] `generateIndex(files: FileRecord[], outputPath: string)` 구현
  - [ ] 각 파일의 메타데이터 수집
  - [ ] JSON 형식으로 변환
  - [ ] `index.json` 파일 생성
  - [ ] 구조:
    ```json
    {
      "files": [
        {
          "fileID": "...",
          "originalPath": "...",
          "exportPath": "...",
          "hash": "...",
          "size": 1234,
          "metadata": { ... }
        }
      ],
      "summary": {
        "totalFiles": 100,
        "bySource": { ... },
        "byType": { ... }
      }
    }
    ```

#### 6.6 타임라인 생성
- [ ] `generateTimeline(files: FileRecord[], outputPath: string)` 구현
  - [ ] 날짜별로 정렬
  - [ ] 타임라인 구조 생성
  - [ ] `timeline.json` 파일 생성
  - [ ] 구조:
    ```json
    {
      "timeline": [
        {
          "date": "2024-01-01",
          "files": [
            {
              "fileID": "...",
              "path": "...",
              "time": "12:00:00",
              "type": "photo",
              "source": "CameraRoll"
            }
          ]
        }
      ],
      "totalFiles": 100
    }
    ```
- [ ] 날짜별 그룹화
- [ ] 시간순 정렬

#### 6.7 통합 Export 함수
- [ ] `exportAll(files: FileRecord[], options: ExportOptions)` 구현
  - [ ] 중복 제거 (옵션)
  - [ ] 폴더 구조 생성
  - [ ] 파일 복사
  - [ ] index.json 생성
  - [ ] timeline.json 생성 (옵션)
  - [ ] ExportResult 반환
  - [ ] 진행 상황 로깅
  - [ ] 에러 수집 및 리포트

#### 6.8 성능 최적화
- [ ] 병렬 파일 복사 (적절한 수준)
- [ ] 진행 상황 표시
- [ ] 중단/재개 기능 (선택적)

#### 6.9 테스트 및 검증
- [ ] 폴더 구조 생성 테스트
- [ ] 파일 복사 테스트
- [ ] JSON 생성 테스트
- [ ] 타임라인 정확도 확인
- [ ] 실제 Export 전체 워크플로우 테스트

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. `createFolderStructure()` 호출 → 폴더 구조 생성 확인
2. `copyFile()` 호출 → 파일 복사 성공
3. `generateIndex()` 호출 → index.json 생성 확인
4. `generateTimeline()` 호출 → timeline.json 생성 확인
5. `exportAll()` 호출 → 전체 Export 성공

**성공 기준:**
- ✅ 폴더 구조 정확히 생성
- ✅ 모든 파일 복사 성공
- ✅ index.json 정확히 생성
- ✅ timeline.json 정확히 생성
- ✅ Export 결과물 검증 가능

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] 실제 백업 데이터로 전체 Export 테스트
- [ ] Export 결과물 구조 확인
- [ ] 성능 확인 (Export 시간)

---

## 📦 PAUSE 7: MCP Commands 통합

### 🎯 목표
- MCP 서버에 명령어 등록
- `media.scan` 구현
- `media.export` 구현
- `media.timeline` 구현
- **실행 가능 여부**: ✅ Cursor에서 MCP 명령어 호출 가능

### ✅ 체크리스트

#### 7.1 MCP 서버 설정
- [ ] `src/server.ts` 업데이트
- [ ] MCP SDK 초기화 확인
- [ ] 서버 시작 로직 확인

#### 7.2 Tool 정의
- [ ] `ListToolsRequestSchema` 핸들러 구현
- [ ] 3개 Tool 등록:
  - [ ] `media.scan`
  - [ ] `media.export`
  - [ ] `media.timeline`
- [ ] 각 Tool의 `inputSchema` 정의
  - [ ] 매개변수 타입 정의
  - [ ] 필수/선택 매개변수 명시

#### 7.3 media.scan 구현
- [ ] `CallToolRequestSchema` 핸들러에서 `media.scan` 처리
- [ ] 입력 검증
  - [ ] `backupPath` 필수 확인
  - [ ] 경로 존재 여부 확인
- [ ] 스캔 실행
  - [ ] `scanAll()` 호출
  - [ ] 진행 상황 로깅
- [ ] 결과 반환
  - [ ] `totalFiles` 계산
  - [ ] `bySource` 집계
  - [ ] `byType` 집계
  - [ ] `scanTime` 측정
  - [ ] 에러 수집
- [ ] 출력 형식:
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
    scanTime: number;
    errors: Array<{ fileID: string; error: string }>;
  }
  ```

#### 7.4 media.export 구현
- [ ] `CallToolRequestSchema` 핸들러에서 `media.export` 처리
- [ ] 입력 검증
  - [ ] `backupPath`, `outputPath` 필수 확인
  - [ ] 옵션 파싱
- [ ] Export 실행
  - [ ] 스캔 먼저 실행 (필요시)
  - [ ] `exportAll()` 호출
  - [ ] 진행 상황 로깅
- [ ] 결과 반환
  - [ ] `exportedFiles` 계산
  - [ ] `failedFiles` 계산
  - [ ] `totalSize` 계산
  - [ ] `exportTime` 측정
  - [ ] 에러 수집
- [ ] 출력 형식:
  ```typescript
  {
    exportedFiles: number;
    failedFiles: number;
    totalSize: number;
    exportTime: number;
    outputPath: string;
    indexPath: string;
    timelinePath?: string;
    errors: Array<{ fileID: string; error: string }>;
  }
  ```

#### 7.5 media.timeline 구현
- [ ] `CallToolRequestSchema` 핸들러에서 `media.timeline` 처리
- [ ] 입력 검증
  - [ ] `backupPath` 필수 확인
  - [ ] 옵션 파싱 (startDate, endDate, source)
- [ ] 타임라인 생성
  - [ ] 스캔 먼저 실행 (필요시)
  - [ ] 필터링 (날짜, 출처)
  - [ ] `generateTimeline()` 호출
- [ ] 결과 반환
  - [ ] 타임라인 데이터 반환
  - [ ] `totalFiles` 계산
- [ ] 출력 형식:
  ```typescript
  {
    timeline: Array<{
      date: string;
      files: Array<{
        fileID: string;
        path: string;
        time: string;
        type: 'photo' | 'video' | 'other';
        source: string;
        metadata: UnifiedMetadata;
      }>;
    }>;
    totalFiles: number;
  }
  ```

#### 7.6 에러 처리
- [ ] 입력 검증 에러 처리
- [ ] 파일 시스템 에러 처리
- [ ] 파싱 에러 처리
- [ ] 사용자 친화적 에러 메시지

#### 7.7 로깅 및 모니터링
- [ ] 진행 상황 로깅
- [ ] 성능 메트릭 로깅
- [ ] 에러 로깅

#### 7.8 테스트 및 검증
- [ ] MCP 서버 시작 테스트
- [ ] 각 Tool 호출 테스트
- [ ] 입력 검증 테스트
- [ ] 에러 처리 테스트
- [ ] Cursor에서 실제 호출 테스트

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. MCP 서버 시작 → 성공
2. Cursor에서 `media.scan` 호출 → 스캔 결과 반환
3. Cursor에서 `media.export` 호출 → Export 성공
4. Cursor에서 `media.timeline` 호출 → 타임라인 반환

**성공 기준:**
- ✅ MCP 서버 정상 시작
- ✅ 모든 Tool이 Cursor에서 호출 가능
- ✅ 입력 검증 동작
- ✅ 에러 처리 동작
- ✅ 결과 정확도 확인

### 📝 다음 Pause로 넘어가기 전 확인
- [ ] Cursor에서 모든 명령어 호출 성공
- [ ] 실제 백업으로 전체 워크플로우 테스트
- [ ] 에러 처리 확인

---

## 📦 PAUSE 8: 테스트 및 최종 검증

### 🎯 목표
- 전체 시스템 통합 테스트
- 성능 최적화
- 문서화
- 버그 수정
- **실행 가능 여부**: ✅ 프로덕션 준비 완료

### ✅ 체크리스트

#### 8.1 통합 테스트
- [ ] 전체 워크플로우 테스트
  - [ ] 백업 스캔 → Export → 타임라인 생성
  - [ ] 실제 iPhone 백업으로 테스트
- [ ] 각 파서 개별 테스트
  - [ ] Photos Parser
  - [ ] KakaoTalk Parser
  - [ ] Downloads Parser
- [ ] 엔진 테스트
  - [ ] Metadata Engine
  - [ ] Dedup Engine
  - [ ] Export Engine
- [ ] MCP 명령어 테스트
  - [ ] `media.scan`
  - [ ] `media.export`
  - [ ] `media.timeline`

#### 8.2 에러 케이스 테스트
- [ ] 존재하지 않는 백업 경로
- [ ] 손상된 Manifest.db
- [ ] 손상된 파일
- [ ] EXIF 없는 파일
- [ ] 카카오톡 DB 없음
- [ ] 권한 문제
- [ ] 디스크 공간 부족

#### 8.3 성능 테스트
- [ ] 대용량 백업 테스트 (10GB+)
- [ ] 메모리 사용량 측정
- [ ] CPU 사용량 측정
- [ ] 처리 시간 측정
- [ ] 병목 지점 식별
- [ ] 최적화 적용

#### 8.4 정확도 검증
- [ ] 메타데이터 추출 정확도
- [ ] 중복 제거 정확도
- [ ] 파일-메시지 매칭 정확도
- [ ] 타임라인 정렬 정확도
- [ ] Export 결과물 검증

#### 8.5 문서화
- [ ] README.md 작성
  - [ ] 프로젝트 개요
  - [ ] 설치 방법
  - [ ] 사용 방법
  - [ ] MCP 설정 방법
- [ ] API 문서 작성
  - [ ] 각 Tool 설명
  - [ ] 매개변수 설명
  - [ ] 예제 코드
- [ ] 코드 주석 정리
  - [ ] 주요 함수 문서화
  - [ ] 복잡한 로직 설명

#### 8.6 버그 수정
- [ ] 발견된 버그 수정
- [ ] 에러 메시지 개선
- [ ] 사용자 경험 개선

#### 8.7 최종 검증
- [ ] 실제 사용 시나리오 테스트
- [ ] 다양한 백업 버전 테스트
- [ ] 다양한 iOS 버전 테스트 (가능한 경우)
- [ ] 사용자 피드백 반영 (가능한 경우)

### 🔍 실행 가능 여부 확인
**확인 방법:**
1. 실제 iPhone 백업으로 전체 워크플로우 실행
2. 모든 기능 정상 동작 확인
3. 성능 측정 및 최적화 확인
4. 문서화 완료 확인

**성공 기준:**
- ✅ 모든 기능 정상 동작
- ✅ 성능 기준 충족
- ✅ 문서화 완료
- ✅ 프로덕션 준비 완료

### 📝 최종 확인
- [ ] 전체 시스템 안정성 확인
- [ ] 사용자 가이드 완성
- [ ] 배포 준비 완료

---

## 📊 진행 상황 추적

### 전체 진행률
- [ ] PAUSE 1: 프로젝트 초기화 + Manifest Parser
- [ ] PAUSE 2: Photos Parser + 기본 메타데이터
- [ ] PAUSE 3: KakaoTalk Parser
- [ ] PAUSE 4: Downloads Parser + Metadata Engine 통합
- [ ] PAUSE 5: Dedup Engine
- [ ] PAUSE 6: Export Engine
- [ ] PAUSE 7: MCP Commands 통합
- [ ] PAUSE 8: 테스트 및 최종 검증

### 각 Pause별 체크포인트
각 Pause를 완료할 때마다:
1. ✅ 모든 체크리스트 항목 완료
2. ✅ 실행 가능 여부 확인 통과
3. ✅ 테스트 통과
4. ✅ 다음 Pause로 진행 가능 확인

---

## 🚀 시작하기

### 첫 번째 단계
**PAUSE 1부터 시작하세요!**

1. 프로젝트 디렉토리 확인
2. `package.json` 생성
3. TypeScript 설정
4. Manifest Parser 구현

각 Pause를 완료한 후, 체크리스트를 확인하고 실행 가능 여부를 검증한 다음 다음 Pause로 진행하세요.

---

## 📝 참고사항

### 개발 원칙
- **점진적 개발**: 각 Pause를 완전히 완료한 후 다음으로 진행
- **실행 가능성 우선**: 이론이 아닌 실제 동작하는 코드
- **테스트 필수**: 각 단계마다 테스트 및 검증
- **에러 처리**: 모든 에러 케이스 고려
- **로깅**: 진행 상황 및 에러 로깅 필수

### 문제 해결
각 Pause에서 문제가 발생하면:
1. 에러 로그 확인
2. 단위 테스트 실행
3. 이전 Pause의 결과 확인
4. 필요시 이전 Pause로 돌아가서 수정

이 로드맵을 따라 단계별로 개발하면, 안정적이고 검증 가능한 iPhone Backup Extractor를 구축할 수 있습니다.

