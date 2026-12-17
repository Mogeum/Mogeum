# 김모금 — Frontend Developer

React / Next.js · Vue / Nuxt · React Native

---

## Direction

기획부터 배포까지 전 과정을 AI와 함께 혼자 완수하는 구조를 만드는 것이 목표입니다.
목표를 이루기 위해 ai를 각자 역할을 가진 비서들이 되고 제가 의사결정과 검수를 맡는 방식으로 사용중입니다.

---

## Tech Stack

| 분야         | 기술                                                    |
| ------------ | ------------------------------------------------------- |
| Frontend     | React, Next.js, Vue 3, Nuxt 3, TypeScript, Tailwind CSS |
| State & Data | Zustand, Pinia, TanStack Query, React Hook Form, Zod    |
| Mobile       | React Native, Expo, expo-router                         |
| Tools        | Figma, Git, Vite, Vercel, Supabase                      |

---

## Projects

### 사이드 프로젝트

**ArtTokTalk** · React Native · Expo · Supabase  
오프라인 전시 접근성 문제를 해결하기 위해 기획·디자인·개발을 혼자 진행한 모바일 앱.  
작품 이미지 위 핫스팟을 터치하면 심층 해설을 바텀시트로 제공하고, 핀치 줌으로 고해상도 감상이 가능합니다.  
→ [GitHub](https://github.com/Mogeum/art-toktalk)

**ArtTokTalk 백오피스** · Next.js · Fastify · Prisma · Turborepo  
ArtTokTalk 앱에 API를 제공하는 Fastify 백엔드와 Next.js 백오피스를 Turborepo 모노레포로 구성.  
백엔드는 Agent가 주도하고 사람이 프론트엔드를 담당하는 AX 방식으로 운영합니다.  
→ [GitHub](https://github.com/Mogeum/art-toktalk-server)

**mood-receipt** · Next.js 16 · NestJS · Prisma · PostgreSQL · Turborepo  
영화·전시·책·공연 등 개인의 문화 경험을 영수증 형태로 기록하고 쌓아보는 노트 서비스.  
Turborepo 모노레포로 web·api·공유 타입 패키지를 함께 관리하고, Google OAuth와 httpOnly 쿠키 기반 JWT 인증을 적용했습니다.  
`*.vercel.app`·`*.onrender.com`이 Public Suffix List에 등록돼 cross-site로 취급되는 쿠키 문제를 Next.js Route Handler 동일 출처 프록시로 해결했습니다.  
요구사항·의사결정·검수는 사람이, 구현은 Claude가 맡는 AI 코딩 방식으로 기능 단위 진행합니다.  
→ [Live](https://mood-receipt-dun.vercel.app/) · [GitHub](https://github.com/Mogeum/mood-receipt)

---

## Contact

kimmogeum@gmail.com
