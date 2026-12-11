# 방콕 챌린지

집에서 할 수 있는 챌린지를 사진과 영상으로 올리고 서로 응원하는 커뮤니티 웹 서비스입니다. (2020년, 프론트엔드 담당)

## 주요 기능
- 카카오 로그인
- 사진과 영상을 여러 장 올리는 게시글 작성, 해시태그
- 카드형 피드, 이미지 슬라이드, 좋아요와 댓글

## 기술 스택
TypeScript, React, Redux, Redux-Saga, styled-components, Storybook, GitHub Actions, AWS S3, CloudFront

## 이 프로젝트에서 해 본 것
- **Atomic Design**: 컴포넌트를 atoms, molecules, organisms, pages로 나누고, 주요 컴포넌트는 Storybook으로 따로 확인하며 개발
- **상태 관리**: 로그인, 모달, 알림 상태를 Redux로 관리하고 비동기 요청은 Redux-Saga로 분리
- **배포 자동화**: GitHub Actions로 빌드 결과를 S3에 올리고 CloudFront 캐시를 갱신하는 흐름 구성
- **모바일 대응**: 화면 크기별 기준을 모아 두고 모바일과 데스크톱 레이아웃을 함께 지원

## 실행
```bash
npm install
npm start
```
