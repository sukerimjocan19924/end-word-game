# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


# 🎮 End Word Game  

## 📌 프로젝트 소개  
**End Word Game**은 **React 기반 프론트엔드 웹 애플리케이션**으로, 사용자가 끝말잇기 규칙에 따라 단어를 이어가며 성공/실패 메시지를 확인할 수 있는 게임 서비스입니다.  
첫 번째 버전은 **초기 단어(startWord)를 기준으로 게임을 시작**하며, 사용자가 입력한 단어의 첫 글자가 이전 단어의 마지막 글자와 일치해야만 게임을 이어갈 수 있도록 구현되었습니다.  

## ✨ 주요 기능  
- 끝말잇기 게임 로직 구현 (단어 규칙 검증 및 메시지 출력)  
- 입력창 자동 포커스 처리로 UX 개선  
- SCSS 변수 활용한 색상·폰트·레이아웃 관리  
- 버튼 hover 효과 및 입력창 focus 효과 제공  
- GitHub Pages / Vercel 배포  

## 🖼️ 구현 화면  
- 현재 단어 표시 및 사용자 입력창  
- 성공/실패 메시지 출력  
- 버튼 및 입력창 스타일링 확인  

## 🛠️ 사용 기술  
- **Frontend**: React, JavaScript, JSX, Vite  
- **State Management**: useState, useEffect, useRef  
- **Component**: WordGame  
- **Styling**: SCSS (WordGame.scss), CSS (index.css, App.css)  
- **Deployment**: GitHub Pages / Vercel  

🔗 **실행 링크**  
👉 [End Word Game 실행하기](https://end-word-game-ten.vercel.app/)  

