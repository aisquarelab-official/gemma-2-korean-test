# Gemma 2는 한글 '배'를 어떻게 이해할까

유튜브 채널 **AI의 핵심 원리 (AIsquare Lab)** 강의의 실험 코드와 결과입니다.

- **모델:** 구글 Gemma 2 9B (`gemma-2-9b-it`)
- **질문:** '강에서 배를 타고 가다가 배를 먹었다'에서 첫 번째 '배'의 의미는?

## 결과

1. 두 '배'의 입력 벡터는 똑같습니다.
2. 42개 층을 지나면 서로 다른 벡터가 됩니다.
3. 모델은 한 토큰씩 답을 만들어, 첫 번째 '배'를 배(船)라고 답했습니다.

코드와 전체 실행 결과: [gemma2_bae_experiment.ipynb](gemma2_bae_experiment.ipynb)

## 직접 실행하는 방법 (Kaggle)

1. 위 노트북 파일을 내려받습니다.
2. Kaggle에서 새 노트북을 만들고 **File → Import Notebook**으로 파일을 불러옵니다.
3. **Add Input → Models**에서 Gemma 2의 Transformers용 `gemma-2-9b-it`를 추가합니다.
4. **Settings → Accelerator → GPU T4 x2**를 선택합니다.
5. 코드 1을 실행합니다. 모델을 불러오는 데 약 30분 걸립니다.
6. 코드 2를 실행합니다. 두 '배'의 벡터와 답변이 나옵니다.

처음이라면 Kaggle 전화번호 인증과 Gemma 사용 동의가 필요합니다.

실행 환경에 따라 벡터의 소수점 값, 답변의 뒷부분, 단계 수가 조금 다를 수 있습니다.
