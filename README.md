# 한성콘크리트 제품 소개 앱

보강토 옹벽 블록·식생 블록·마감 블록·잔디 블록·담장 블록 5개 카테고리 제품 카탈로그 + 시공 갤러리 모바일 웹앱.

## 구조
```
hsblock-app/
├── index.html              ← 단일 HTML 진입점
└── images/
    ├── products/           ← 제품 사진 14장
    └── gallery/            ← 시공 사진 10장
```

## 기준
FHWA-NHI-10-024 / NCMA SRW Design Manual / KDS 11 80 10:2025 / KCS 11 80 10 / AASHTO LRFD

## 사진 교체
`index.html` 안 `const PRODUCTS` 데이터의 각 항목 `image` 경로, 또는 `const CASES` 의 `photo` 경로를 변경하면 됩니다. 새 사진은 `images/products/` 또는 `images/gallery/` 폴더에 추가.

© 2026 HANSEONG CONCRETE
