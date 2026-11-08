# QSM MP-PCA Denoising Comparison

공개 5-echo QSM 데이터에서 다섯 가지 MP-PCA denoising 방법을 비교하는 프로젝트이다.

모든 방법은 동일한 noisy complex GRE 데이터와 동일한 조건에서 실행하며, denoising 결과를 clean magnitude reference와 비교하여 정량적으로 평가한다.

## Dataset

- Dataset: QSM Consensus Paper Example Data v0.2.1
- DOI: https://doi.org/10.5281/zenodo.7795492
- Scanner: Siemens Prisma_fit 3T
- Sequence: Monopolar 3D multi-echo GRE
- Number of echoes: 5

원본 데이터는 파일 크기와 재배포 문제로 이 저장소에 포함하지 않는다.  
다운로드 및 생성 파일에 관한 내용은 `data/README.md`를 참고한다.

## Compared Methods

다음 다섯 가지 MP-PCA 방법을 비교한다.

1. **Magnitude MP-PCA**
   - Complex GRE를 magnitude로 변환한 뒤 MP-PCA를 적용한다.
   - Phase는 denoising하지 않는다.

2. **Real/Imaginary Split MP-PCA**
   - Real과 Imaginary 성분을 분리한다.
   - 두 성분에 signed MP-PCA를 각각 독립적으로 적용한다.

3. **Real/Imaginary Combined MP-PCA**
   - 5개 Real echo와 5개 Imaginary echo를 10개 feature로 결합한다.
   - 결합된 배열에 signed MP-PCA를 한 번 적용한다.

4. **Direct Complex MP-PCA**
   - 5개 complex echo를 분리하지 않고 직접 사용한다.
   - Hermitian complex covariance를 이용한다.

5. **Complex Wishart MP-PCA**
   - Complex covariance eigenspectrum을 finite-size Complex Wishart 기준으로 분류한다.
   - Noise component를 제거하고 retained signal component로 complex patch를 복원한다.

## Experimental Settings

- Noise levels: 10%, 30%, 50%
- Random seed: 42
- Patch radius: 2
- Patch size: 5 × 5 × 5
- Echoes: 5
- Denoising region: full volume
- Evaluation ROI: brain mask
- Complex Wishart alpha: 0.99

Brain mask와 QSM mask는 MP-PCA denoising 자체에는 사용하지 않고, 결과 검증과 평가 및 시각화에 사용한다.

## Evaluation Metrics

모든 방법을 magnitude 기준으로 통일한 뒤 다음 지표를 계산한다.

- **PSNR**: 높을수록 좋음
- **SSIM**: 높을수록 좋음
- **NRMSE**: 낮을수록 좋음
- **HFEN**: 낮을수록 좋음

각 noise level과 방법에 대해 5개 echo를 개별적으로 평가하고, 별도로 5-echo 평균을 계산한다.

PSNR과 NRMSE는 모두 전체 magnitude 오차에 기반하므로 서로 완전히 독립적인 증거로 해석하지 않는다. SSIM은 구조 유사성, HFEN은 경계 및 고주파 구조 보존을 보완적으로 평가한다.

## Repository Structure

```text
.
├─ configs/
│  └─ paths.example.json
│
├─ data/
│  └─ README.md
│
├─ notebooks/
│  ├─ 01_Load_data.ipynb
│  ├─ 02_Add_noise.ipynb
│  ├─ 03_Magnitude.ipynb
│  ├─ 04_Real_Imag.ipynb
│  ├─ 05_Real_Imag_Combined.ipynb
│  ├─ 06_Direct_Complex.ipynb
│  ├─ 07_Complex_Wishart.ipynb
│  └─ 08_Evaluate_Metrics.ipynb
│
├─ src/
│  ├─ localpca.py
│  └─ localpca_dn.py
│
├─ LICENSES/
│  └─ DIPY_LICENSE.txt
│
├─ results/
│  ├─ magnitude/
│  ├─ real_imag/
│  ├─ real_imag_combined/
│  ├─ direct_complex/
│  ├─ complex_wishart/
│  └─ evaluation/
│
├─ .gitignore
├─ requirements.txt
└─ README.md
```

대용량 NPZ 및 MAT 파일은 Git에서 제외한다. GitHub에는 코드, 설명, 최종 CSV와 대표 PNG 결과만 포함한다.

## Installation

Python 환경에서 다음 명령으로 필요한 패키지를 설치한다.

```bash
pip install -r requirements.txt
```

## Path Configuration

`configs/paths.example.json`을 복사하여 `configs/paths.json`을 만든다.

```text
configs/paths.example.json
→ configs/paths.json
```

`configs/paths.json`의 `dataset_root`를 데이터셋이 저장된 실제 경로로 변경한다.

예시:

```json
{
  "dataset_root": "CHANGE_ME/QSM_Consensus_Paper_Example_Data_Result_Code",
  "project_root": ".",
  "processed_dir": "data/processed",
  "results_dir": "results"
}
```

`configs/paths.json`에는 사용자 컴퓨터의 개인 경로가 들어가므로 Git에서 제외한다.

## Execution Order

노트북은 다음 순서로 실행한다.

1. `01_Load_data.ipynb`
   - 원본 magnitude와 phase 로드
   - Radian phase 변환
   - 5-echo complex GRE 구성
   - Brain/QSM mask 준비
   - Processed NPZ 저장

2. `02_Add_noise.ipynb`
   - 10%, 30%, 50% complex Gaussian noise 추가
   - Seed 42 사용
   - Noise별 NPZ 저장

3. `03_Magnitude.ipynb`
   - Magnitude MP-PCA 실행

4. `04_Real_Imag.ipynb`
   - Real/Imaginary Split MP-PCA 실행

5. `05_Real_Imag_Combined.ipynb`
   - Real/Imaginary Combined MP-PCA 실행

6. `06_Direct_Complex.ipynb`
   - Direct Complex MP-PCA 실행

7. `07_Complex_Wishart.ipynb`
   - Complex Wishart MP-PCA 실행

8. `08_Evaluate_Metrics.ipynb`
   - PSNR, SSIM, NRMSE, HFEN 계산
   - Echo별 결과와 5-echo 평균 저장
   - 비교표와 그래프 생성

노트북 03–07은 같은 noisy 입력을 사용하므로, 02 실행 이후에는 각 방법을 독립적으로 실행할 수 있다. 모든 방법의 결과가 생성된 후 08 평가 노트북을 실행한다.

## Generated Data

`01_Load_data.ipynb` 실행 결과:

```text
data/processed/
└─ qsm_consensus_siemens_monopolar_complex.npz
```

`02_Add_noise.ipynb` 실행 결과:

```text
data/noisy/
├─ qsm_siemens_monopolar_noise10_seed42.npz
├─ qsm_siemens_monopolar_noise30_seed42.npz
└─ qsm_siemens_monopolar_noise50_seed42.npz
```

이 파일들은 크기가 크므로 GitHub 저장소에는 포함하지 않는다.

## Results

각 방법의 대용량 MAT 결과는 로컬에서 다음 폴더에 생성된다.

```text
results/magnitude/
results/real_imag/
results/real_imag_combined/
results/direct_complex/
results/complex_wishart/
```

MAT 파일은 Git에서 제외하고, 각 noise level의 대표 PNG만 GitHub에 포함한다.

최종 평가 결과는 다음 폴더에 저장된다.

```text
results/evaluation/
```

주요 결과 파일:

```text
metrics_echo_level.csv
metrics_summary_5echo_mean.csv
best_method_by_noise.csv

psnr_table.csv
ssim_table.csv
nrmse_table.csv
hfen_table.csv

psnr_plot.png
ssim_plot.png
nrmse_plot.png
hfen_plot.png

psnr_by_echo.png
ssim_by_echo.png
nrmse_by_echo.png
hfen_by_echo.png
```

### Example Evaluation Figures

![PSNR comparison](results/evaluation/psnr_plot.png)

![SSIM comparison](results/evaluation/ssim_plot.png)

![NRMSE comparison](results/evaluation/nrmse_plot.png)

![HFEN comparison](results/evaluation/hfen_plot.png)

## Interpretation Notes

이 프로젝트의 최종 평가는 **QSM reconstruction 전 complex GRE의 magnitude 품질**을 비교한다.

따라서 이 평가에서 가장 좋은 방법이 최종 susceptibility map에서도 반드시 가장 좋다고 단정할 수는 없다. 실제 QSM 정확도까지 결론에 포함하려면 동일한 QSM reconstruction을 적용한 뒤 susceptibility map을 별도로 평가해야 한다.

또한 5개 echo는 독립적인 피험자나 반복 실험이 아니다. 따라서 echo 간 표준편차를 통계적 불확실성이나 유의성으로 해석하지 않는다.

## Acknowledgements

사용한 공개 QSM 데이터셋:

- QSM Consensus Paper Example Data v0.2.1  
  https://doi.org/10.5281/zenodo.7795492

### Third-party Code

`src/localpca.py`와 `src/localpca_dn.py`는 DIPY의
`dipy/denoise/localpca.py`를 바탕으로 수정한 코드이다.

- Original source: https://github.com/dipy/dipy/blob/master/dipy/denoise/localpca.py
- DIPY license: BSD 3-Clause License
- Included license text: `LICENSES/DIPY_LICENSE.txt`

해당 파일에는 원본 출처와 라이선스 안내를 파일 상단에 표시하였다.
