# 효창공원 건축 설계 프레젠테이션 (GitHub Pages 배포용)

GitHub Pages에 올려 **단일 웹 링크로 어디서나 바로 발표**할 수 있도록 용량을 최적화하여 분할 구성한 패키지입니다.

## 폴더 구성
- `index.html` — 발표 본체 (메인 진입 파일)
- `.nojekyll` — GitHub Pages 정적 파일 원본 서빙 설정
- `assets/` — 3D 뷰어, 인터랙티브 레이어/단면, 타임랩스 영상, 고화질 이미지 리소스 (모든 단일 파일 15 MB 미만)

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(Repository)를 생성합니다. (Public 권장)
2. 이 폴더(`new project 17`) 안의 모든 파일(`index.html`, `.nojekyll`, `README.md`, `assets/` 폴더 전체)을 저장소 루트에 업로드합니다.
   - 모든 파일이 **25 MB 미만**이므로 GitHub 웹 화면 드래그 앤 드롭 또는 GitHub Desktop / `git push` 모두 Git LFS 없이 그대로 업로드할 수 있습니다.
3. 저장소 상단 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source**를 `Deploy from a branch`로 두고, Branch를 `main` / `/ (root)`로 선택한 뒤 **Save**를 누릅니다.
5. 약 1~2분 후 생성되는 `https://<아이디>.github.io/<저장소명>/` 주소로 접속하면 전체 42슬라이드 프레젠테이션이 바로 실행됩니다.
