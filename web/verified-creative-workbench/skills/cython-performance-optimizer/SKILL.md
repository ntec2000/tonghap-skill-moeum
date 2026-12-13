---
name: cython-performance-optimizer
description: Benchmark Python CPU bottlenecks and apply Cython selectively with verified correctness, speedup, and fallback.
---
# Cython 성능 최적화 스킬

## 참고 자료
- 사용자 제공: https://www.clcoding.com/2026/10/python-vs-cython-how-to-make-python.html
- 공식 문서: https://cython.readthedocs.io/
- 게시글의 7.37초 / 0.0595초 = 약 123.9배는 특정 예제의 주장이지 일반적인 성능 보장이 아니다.

## 실행 원칙
1. 원본 코드·데이터를 백업하고 Python/Cython/컴파일러/운영체제/CPU/입력 규모를 기록한다.
2. 동일 입력에 대한 정확성 테스트를 먼저 만든다. cProfile 등으로 CPU 병목을 측정한다.
3. 알고리즘 개선, NumPy 벡터화, 캐싱 등 대안을 먼저 검토한다.
4. 반복적인 수치 계산, 타입이 명확한 루프 등 실제 병목에만 Cython의 cdef/cpdef, 타입 선언, typed memoryview를 검토한다.
5. 최소한의 .pyx 또는 순수 Python 타입 주석을 도입하고 Python 대체 경로를 유지한다. 정수 오버플로·부동소수점·예외 의미가 달라지지 않도록 한다.
6. 동일 환경에서 여러 차례 워밍업과 반복 측정으로 실행시간 중앙값과 분산을 비교한다. 컴파일 시간과 실행 시간을 구분한다.
7. 속도 향상 배수 = 기존 Python 실행시간 / Cython 실행시간. 데이터 변환 및 호출 비용을 포함한다.
8. 회귀 테스트, 운영체제별 빌드·배포 가능성, 보안·유지보수 비용을 확인한다. 개선이 없으면 변경을 되돌린다.
9. 실제 설치·컴파일·테스트 여부를 구분하여 보고하고, 확인하지 않은 성능을 보장하지 않는다.

## 적용 범위
- 족보 OCR 앱: 실제 Python 병목이 확인된 문자 후처리·관계 분석 루프 등에만 검토. OCR 모델 추론이나 I/O가 병목이면 Cython만으로 해결되지 않는다.
- 까까바 HTML/JS 웹사이트: 브라우저 JavaScript에 Cython을 직접 적용하는 방식은 권장하지 않는다.
- 기존 소스·원본 이미지·PDF·사용자 데이터 보존, 유료 도구 무단 사용 금지.

## 호출 예시
'이 Python 프로젝트를 프로파일링하고 Cython으로 빨라질 수 있는 부분만 최소 수정해 주세요. 정확성 테스트와 반복 벤치마크 결과를 보고하고 원본은 보존하세요.'
