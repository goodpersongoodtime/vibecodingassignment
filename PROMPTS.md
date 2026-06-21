# AI Coding Tools Prompt Logs

본 문서는 Grasp-Transformer 논문 구현 및 Colab 환경 최적화를 위해 AI 코딩 어시스턴트에게 입력하여 문제를 해결한(Vibe Coding) 프롬프트 기록입니다.

### 1. 환경 설정 및 데이터셋 준비 프롬프트
* **Prompt 1:** "GitHub에서 `WangShaoSUN/grasp-transformer` 저장소를 클론하고 워킹 디렉토리를 변경하는 코드를 작성해줘. 그리고 구글 드라이브 마운트 후, 기존 데이터셋의 pcd 파일들을 `dataset/01` 하위 폴더를 만들어서 일괄 이동시키는 쉘 명령어도 알려줘."
* **Prompt 2:** "모델 학습 결과를 잃어버리지 않게 `main.py` 파일의 argparse 기본 output 경로를 `/content/drive/MyDrive/grasp_output`으로 일괄 수정하는 sed 코드를 작성해줘."

### 2. Numpy 및 버전 호환성 버그 해결 프롬프트
* **Prompt 3:** "최신 파이썬 환경에서 코드를 돌리니 `module 'numpy' has no attribute 'int'` 에러가 나. 프로젝트 폴더 내 모든 파이썬 파일에서 `np.int`, `np.float`, `np.bool` 같은 구형 문법을 파이썬 기본 자료형(`int`, `float`, `bool`)으로 한 번에 바꿔주는 Python 정규표현식 코드를 짜줘."
* **Prompt 4:** "로컬이 아닌 코랩 환경이라 학습 평가 중에 Matplotlib 백엔드 에러가 나면서 멈춰. `evaluation.py` 내의 `TkAgg` 설정을 찾아 코랩 호환용인 `Agg` 백엔드로 자동 변환하는 파이썬 코드를 만들어줘."

### 3. 데이터 증강(Data Augmentation) 로직 디버깅 프롬프트
* **Prompt 5:** "`utils/dataset_processing/grasp.py` 코드에서 행렬 연산 시 `np.dot(R, ...)` 부분에서 차원 불일치 에러가 발생하고 있어. R의 잉여 차원을 깎아내는 `np.squeeze()`를 적용하도록 코드를 고치고, Zoom 함수의 `factor` 변수가 정수로 들어와서 생기는 오류를 막기 위해 float로 강제 형변환하는 패치 코드를 작성해줘."

### 4. 시각화 스크립트 수술 및 모델 매핑(State Dict) 프롬프트
* **Prompt 6:** "모델을 로드할 때 `net = torch.load(args.network)` 방식에서 클래스 구조 불일치 에러가 뜹니다. 해당 코드를 지우고, `SwinTransformerSys` 모델 구조를 명시적으로 불러온 다음 `load_state_dict()`를 통해 가중치만 안전하게 덮어쓰도록 `visulaize_heatmaps.py` 코드를 완전히 재작성해줘. 모델은 GPU(device)로 할당해줘."
* **Prompt 7:** "히트맵 시각화 이미지를 저장했는데 RGB 원본 이미지가 까맣게만 나와. 텐서를 numpy로 변환하는 과정에서 픽셀 스케일이 꼬인 것 같은데, 이미지를 정규화해서 `[0, 1]` 범위로 Min-Max 스케일링한 뒤 Matplotlib으로 저장하는 코드를 히트맵 시각화 코드에 추가해줘."

### 5. 학습 자동화 및 최적 모델 스캔 프롬프트
* **Prompt 8:** "에포크 20으로 `main.py` 학습을 실행하는 명령어를 적어줘. 그리고 학습이 끝난 후 `output/models/` 폴더 하위를 전부 뒤져서, 파일 이름에 `iou_0.00`이 들어간 실패한 모델을 제외하고 가장 최근에 생성된 유효한 최고 성능 모델(`.pt`)을 자동으로 찾아 히트맵 시각화 스크립트를 실행시키는 파이썬 코드를 짜줘."
