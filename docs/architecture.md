# 아키텍처

Rekian은 문서 자동화를 세 가지 책임으로 분리합니다.

## 1. `hwpx-rekian`

`hwpx-rekian`은 읽기 담당이자 재기안 설계자입니다.

레퍼런스 문서에서 무엇을 보존할지 판단합니다.

- 문서 유형과 보고 장르
- 제목, 결재, 본문, 붙임, 표, 이미지 구역
- 문단 밀도와 공문서 문체
- 새 내용으로 교체해야 할 의미 슬롯

원본 레퍼런스를 다시 읽기 전에, 캐시된 `rekian-library` 프로필을 우선 사용해야 합니다.

## 2. `rekian-library`

`rekian-library`는 공개해도 안전한 자산 저장소입니다.

저장하는 것:

- `formats/*/format.json`: 재사용 가능한 서식 메타데이터
- `formats/*/format_profile.json`: 캐시된 구조 프로필
- `formats/*/placeholder_schema.json`: 의미 슬롯 입력 계약
- `contents/*/content.json`: 재사용 가능한 콘텐츠 예시
- `table_profiles/*/table_profile.json`: 재사용 가능한 표 패턴
- `taxonomies/document_types.json`: 문서 유형 라우팅 규칙

라이브러리에는 원본 레퍼런스 문서를 저장하지 않습니다.

## 3. `hwp-com-writer`

`hwp-com-writer`는 실행(쓰기) 백엔드입니다.

Rekian 프로필을 받아서 다음을 사용합니다.

- 한컴 COM: 네이티브 레이아웃 작업, SaveAs, 표 삽입, 스타일 적용
- HWPX XML 후처리: 셀 배경색, 표 플래그, 들여쓰기 단위, 공문서 문단 정리 등 COM이 잘 못하는 부분 보정

## 핸드오프 흐름

```text
사용자 요청
  ↓
rekian-library 서식/콘텐츠 조회
  ↓
hwpx-rekian 레퍼런스/프로필 판단
  ↓
format_profile.json + placeholder_schema.json
  ↓
hwp-com-writer COM 실행
  ↓
HWPX XML 후처리
  ↓
한컴에서 열어 렌더링 검증
```

## 운용 규칙

가장 작고 신뢰할 수 있는 수단을 씁니다.

- 캐시된 프로필로 충분하면 프로필을 쓴다.
- XML 치환이 구조적으로 안전하면 순수 Python 워크플로우를 유지한다.
- 시각적 충실도가 한컴 렌더러에 달려 있으면 COM-writer에 작업을 넘긴다.
- 원본 레퍼런스가 필요하면 정제된 프로필만 추출하고, 원본 파일은 라이브러리 밖에 둔다.
