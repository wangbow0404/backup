# Figma MCP 서버 설정 가이드

## Figma Access Token

⚠️ **보안 주의**: 실제 토큰은 환경 변수나 로컬 설정 파일에 저장하세요. 이 파일에는 토큰을 직접 포함하지 마세요.

토큰 생성 방법:
1. Figma → Settings → Personal Access Tokens
2. "Generate new token" 클릭
3. 토큰 복사 및 안전하게 보관

## Cursor MCP 설정 방법

### 방법 1: Cursor 설정 UI
1. Cursor 열기
2. `Cmd + ,` (또는 `Ctrl + ,`) - 설정 열기
3. 검색창에 "MCP" 입력
4. "MCP Servers" 또는 "Model Context Protocol" 섹션 찾기
5. "Add Server" 또는 "+" 버튼 클릭
6. 다음 정보 입력:
   - **Name**: `figma`
   - **Command**: `npx`
   - **Args**: `["-y", "@modelcontextprotocol/server-figma"]`
   - **Environment Variables**:
     - `FIGMA_ACCESS_TOKEN`: `YOUR_FIGMA_ACCESS_TOKEN_HERE` (실제 토큰으로 교체)

### 방법 2: 설정 파일 직접 수정

#### macOS 설정 파일 위치
```
~/Library/Application Support/Cursor/User/settings.json
```

또는 MCP 전용 설정 파일:
```
~/.cursor/mcp.json
```

#### 설정 예시 (JSON 형식)
```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-figma"
      ],
      "env": {
        "FIGMA_ACCESS_TOKEN": "YOUR_FIGMA_ACCESS_TOKEN_HERE"
      }
    }
  }
}
```

## 설정 확인

설정 후 Cursor를 재시작하고, 다음을 확인하세요:

1. **MCP 서버 상태 확인**
   - Cursor 하단 상태바에서 MCP 서버 상태 확인
   - 또는 Cursor 설정에서 MCP 서버 목록 확인

2. **Figma MCP 사용 테스트**
   - Cursor 채팅에서 Figma 관련 명령 시도
   - 예: "Figma 파일 목록 가져오기"

## 문제 해결

### MCP 서버가 시작되지 않는 경우
1. Node.js가 설치되어 있는지 확인:
   ```bash
   node --version
   ```
2. npx가 작동하는지 확인:
   ```bash
   npx --version
   ```
3. Figma 패키지 설치 테스트:
   ```bash
   npx -y @modelcontextprotocol/server-figma
   ```

### 토큰이 유효하지 않은 경우
1. Figma → Settings → Personal Access Tokens에서 토큰 확인
2. 토큰이 만료되지 않았는지 확인
3. 필요한 권한이 있는지 확인

## 참고 자료
- [Figma MCP Server GitHub](https://github.com/modelcontextprotocol/servers/tree/main/src/figma)
- [MCP Documentation](https://modelcontextprotocol.io/)

