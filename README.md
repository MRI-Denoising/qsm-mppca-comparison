# QSM MP-PCA Denoising Comparison

공개 다중 에코 복소 GRE MRI에서 데이터 표현 방식이 다른 다섯 가지 MP-PCA
잡음 제거 방법을 비교한다. 평가 대상은 **magnitude 복원**, **입력 위상 오차**,
**최종 자화율 지도(QSM)의 오차**다. 각 잡음 수준에서 잡음 제거 전의
Noisy 조건을 함께 비교한다.

## 데이터와 실험 조건

- 데이터셋: [QSM Consensus Paper Example Data v0.2.1](https://doi.org/10.5281/zenodo.7795492)
- 촬영 조건: Siemens Prisma_fit 3 T, monopolar 3D multi-echo GRE, 1 mm 등방성 복셀
- 에코 시간: 5.25, 11.08, 16.91, 22.74, 28.57 ms
- 추가 잡음: 10%, 30%, 50%, seed 42
- MP-PCA 패치: 반경 2, 5 × 5 × 5 복셀, 전체 볼륨 처리
- 최종 Complex Wishart 설정: α = 0.999

복소 영상의 실수부와 허수부에 서로 독립인 평균 0의 Gaussian 잡음을 더했다.
각 성분의 잡음 표준편차는 공식 뇌 마스크 안에서 구한 5개 에코의 평균
magnitude에 잡음 비율을 곱해 정했다. 세 잡음 수준은 같은 seed로 생성한
잡음 패턴을 사용하며, 잡음의 크기가 다르다.

## 비교 방법

| 방법 | MP-PCA에 사용하는 표현 |
| --- | --- |
| Magnitude MP-PCA | 5개 에코의 magnitude |
| Real/Imaginary Split | 실수부와 허수부를 각각 처리 |
| Real/Imaginary Combined | 실수부 5채널과 허수부 5채널을 결합 |
| Direct Complex | 5개 에코의 복소 신호를 직접 처리 |
| Complex Wishart | 복소 신호를 사용하고, 유한 표본의 Wishart 최대 고유값 분포로 잡음 성분을 판정 |

Magnitude MP-PCA의 QSM 입력에는 잡음 제거된 magnitude와 동일한 잡음 수준의
Noisy phase를 사용했다. 다른 네 방법은 각자의 복소 출력에서 magnitude와
phase를 추출했다.

## 평가 방법

| 평가 | 대리 기준 | 지표 및 평가 영역 |
| --- | --- | --- |
| Magnitude 복원 | 추가 잡음을 넣기 전 원본 magnitude | 공식 뇌 마스크 기준 PSNR, SSIM, NRMSE, HFEN. 에코별 계산 후 5개 에코 평균 |
| 입력 위상 | 추가 잡음을 넣기 전 원본 phase | 공식 뇌 마스크 안에서 에코별 circular RMSE(rad) 계산 후 5개 에코 평균 |
| 최종 QSM | 원본 GRE에서 동일한 설정으로 재구성한 QSM | 잡음 수준별 공통 평가 영역의 RMSE(ppm), NRMSE, Noisy 대비 RMSE 변화율 |

QSMbly의 Standard 파이프라인에서 ROMEO 위상 펼침, V-SHARP 배경장 제거,
RTS 쌍극자 역산을 사용했다. 모든 재구성에 공개 데이터셋의 동일한 뇌 마스크
(`mask_brain.nii.gz`)를 입력하고, 재구성 영역의 평균 자화율을 기준으로
지도의 영점을 맞췄다.

최종 QSM은 원본 1개와 잡음 수준별 6개로 총 19개다. 각 잡음 수준의
QSM 오차를 비교할 때는 일곱 지도에서 저장값이 0이 아닌 영역의 교집합을
공통 평가 영역으로 사용했다.

## 주요 결과

| 평가 | 최종 결과 |
| --- | --- |
| Magnitude | Combined가 세 잡음 수준에서 평균 PSNR이 가장 높고 NRMSE·HFEN이 가장 낮았다. 평균 SSIM은 10%·30%에서 Magnitude, 50%에서 Combined가 가장 높았다. |
| 입력 위상 | 세 잡음 수준 모두에서 Combined의 5개 에코 평균 circular RMSE가 가장 낮았다. |
| 최종 QSM | 원본 QSM 대비 RMSE가 가장 낮은 방법은 10%에서 Combined, 30%에서 Wishart, 50%에서 Split이었다. |

입력 위상 오차와 최종 QSM 오차의 순위는 30%·50% 조건에서 달랐다.
이 결과는 공개 MRI 한 피험자와 잡음 seed 1개에 대한 관찰이다.
원본 magnitude·phase와 원본으로 재구성한 QSM은 대리 기준이다.

## 노트북과 결과 파일

| 단계 | 사용 파일과 역할 |
| --- | --- |
| 데이터 준비와 잡음 제거 | `01_Load_data.ipynb`로 원본을 준비하고, `02_Add_noise.ipynb`로 잡음을 추가한 뒤 03–06번에서 네 방법을 실행한다. |
| Wishart α 민감도 분석 | `07_Complex_Wishart_Alpha_Run.ipynb`로 후보별 복원 결과를 생성한다. 08번 Alpha Evaluation과 09번 Sensitivity Analysis에서 후보별 지표를 평가하고 분석한다. |
| QSM 예비 입력 준비 | `10_Prepare_QSM_Inputs.ipynb`는 30% 조건의 예비 NIfTI 변환 예제다. |
| 최종 QSM 비교 | [11번 노트북](notebooks/11_Evaluate_QSM_Results.ipynb)에서 저장된 QSM 지도 19개를 읽어 평가한다. |
| 입력 위상 평가 | [12번 노트북](notebooks/12_Evaluate_Phase_Error.ipynb)에서 저장된 입력 phase와 공개 원본 phase를 비교한다. |
| 최종 magnitude 평가 | [13번 노트북](notebooks/13_Final_Magnitude_Evaluation.ipynb)에서 α=0.999를 포함한 최종 magnitude 지표와 그래프를 생성한다. |

`07_Complex_Wishart.ipynb`, `08_Evaluate_Metrics.ipynb`, `results/evaluation/`은
α=0.99를 사용한 초기 비교 기록이다. 최종 magnitude 결과는
[5개 에코 평균 CSV](results/evaluation_final/metrics_summary_5echo_mean.csv)를 참조한다.
α 후보별 지표는 [민감도 분석 결과](results/evaluation_alpha/)에 있다.

![최종 magnitude PSNR 비교](results/evaluation_final/psnr_plot.png)

## 실행 환경과 데이터 배치

```bash
pip install -r requirements.txt
```

`configs/paths.example.json`을 `configs/paths.json`으로 복사하고
`dataset_root`를 공개 원본 데이터셋을 풀어 둔 경로로 지정한다.
원본 데이터와 생성 파일에 관한 설명은 [데이터 안내](data/README.md)를 참고한다.

대용량 NPZ·MAT·NIfTI 및 개인 경로가 포함된 설정 파일은 저장소에서 제외한다.
노트북을 직접 다시 실행할 때는 아래 경로에 실험 파일을 배치한다.

| 노트북 | 별도로 필요한 파일 |
| --- | --- |
| 11번 | `results/qsm/runs/`의 최종 QSM NIfTI 19개 |
| 12번 | 공개 원본 phase와 공식 뇌 마스크, `results/qsm/inputs/`의 입력 phase NIfTI |
| 13번 | `data/processed/`, `data/noisy/`의 NPZ와 각 방법의 MAT. 최종 Wishart 파일은 `results/complex_wishart_alpha_run/`의 α=0.999 결과 |

Wishart α 실행 노트북은 Linux의 `fork` 기반 병렬 처리를 사용한다.
α 실행 시 환경 변수 `WISHART_ALPHA`로 값을 지정한다.

## 출처

- [QSM Consensus Paper Example Data v0.2.1](https://doi.org/10.5281/zenodo.7795492)
- [QSMbly](https://github.com/astewartau/qsmbly)
- `src/localpca.py`와 `src/localpca_dn.py`는
  [DIPY의 localpca.py](https://github.com/dipy/dipy/blob/master/dipy/denoise/localpca.py)를
  바탕으로 수정했다. DIPY 라이선스는 [BSD 3-Clause](LICENSES/DIPY_LICENSE.txt)다.