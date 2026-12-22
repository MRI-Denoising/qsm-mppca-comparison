# Data

이 폴더에는 공개 원본 데이터로부터 생성한 중간 데이터와 QSM 입력 파일이
저장된다.

대용량 NPZ, MAT, NIfTI 파일은 Git 저장소에는 포함하지 않는다.
다만 실험을 수행한 로컬 작업 폴더에는 해당 파일이 존재할 수 있다.

## 원본 데이터

- 데이터셋: QSM Consensus Paper Example Data v0.2.1
- DOI: https://doi.org/10.5281/zenodo.7795492
- Scanner: Siemens Prisma_fit 3 T
- Sequence: Monopolar 5-echo GRE

원본 데이터셋은 프로젝트 폴더 밖에 별도로 보관한다.
실제 위치는 `configs/paths.json`의 `dataset_root`에서 지정한다.

`configs/paths.json`에는 개인 PC의 절대경로가 포함되므로 Git에 올리지 않는다.

## `processed`

`notebooks/01_Load_data.ipynb`를 실행하면 다음 파일이 생성된다.

```text
data/processed/
└─ qsm_consensus_siemens_monopolar_complex.npz
```

이 파일에는 공개 원본 데이터에서 불러온 복소 MRI, echo time,
affine, brain mask 및 QSM mask가 저장된다.

## `noisy`

`notebooks/02_Add_noise.ipynb`를 실행하면 다음 파일이 생성된다.

```text
data/noisy/
├─ qsm_siemens_monopolar_noise10_seed42.npz
├─ qsm_siemens_monopolar_noise30_seed42.npz
└─ qsm_siemens_monopolar_noise50_seed42.npz
```

잡음 조건은 10%, 30%, 50%이며 random seed는 42다.
세 조건은 동일한 표준정규 잡음 패턴을 사용하고 잡음 크기만 다르다.

## `qsm_inputs`

`notebooks/10_Prepare_QSM_Inputs.ipynb`에서 QSMbly 입력용 NIfTI를 생성한다.

현재 `data/qsm_inputs/pilot_noise30/`은 30% 잡음 조건에서 다음 네 경우를
비교하기 위해 만든 예비 입력이다.

- Original
- Noisy 30%
- Complex Wishart α=0.99
- Complex Wishart α=0.999

이 폴더에는 magnitude·phase NIfTI, brain mask, QSM mask 및
`pilot_metadata.json`이 포함된다.

이 예비 입력은 최종 19개 QSM 평가 전체가 아니다.
최종 QSM 평가에 사용한 입력과 재구성 결과는 다음 위치에 있다.

```text
results/qsm/inputs/
results/qsm/runs/
```

## Git 포함 여부

다음 대용량 파일 형식은 `.gitignore`에 의해 Git에서 제외된다.

- `*.npz`
- `*.mat`
- `*.nii`
- `*.nii.gz`
- `*.h5`
- `*.hdf5`

따라서 Git 저장소만 복제하면 이 폴더의 실험 데이터는 복원되지 않는다.
실험 재현을 위해서는 원본 데이터셋을 별도로 내려받고 노트북을 순서대로
실행하거나, 기존 대용량 파일을 별도로 백업해야 한다.