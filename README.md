# camera360_distortion

360° fisheye 렌즈의 왜곡을 실험적으로 시뮬레이션하고, 동일한 모델로 역보정하는 데모 HTML입니다. `camera-360.html` 하나만 열어도 브라우저에서 바로 테스트할 수 있습니다.

## 구성
- **Forward Fisheye 시뮬레이션**: 일반 웹캠 프레임을 WebGL로 fisheye 다항식 모델에 따라 왜곡해서 360 뷰(구면 투영)로 보여 줍니다.
- **Inverse Rectification**: 동일한 모델을 사용해 fisheye 프레임을 다시 평면(직선) 영상으로 펼쳐 비교합니다.
- **Calibration Preset**: Equidistant 180°, Equisolid 200° 기본 프로파일과 사용자 정의 모드 제공. 계수는 목표 렌즈에 맞춰 교체할 수 있습니다.
- **가이드 라인**: 피사체 구도와 각도 변화를 확인할 수 있도록 fisheye 뷰 위에 각도 별 동심원/십자선을 표시합니다.

## 사용 방법
1. 로컬 서버 실행 (예: `python3 -m http.server`).
2. 브라우저에서 `camera-360.html`을 열고 "카메라 시작"을 눌러 권한을 허용합니다.
3. "왜곡 보정" 버튼을 켜면 아래 요소들이 활성화됩니다.
   - 상단 360 뷰: 렌즈 시뮬레이션이 적용된 결과.
   - 하단 직선 보정 프레임: 같은 모델로 역보정된 영상.
4. 우측 컨트롤로 프리셋을 바꾸거나 `보정 FOV` 슬라이더로 값을 조정할 수 있습니다.
   - 슬라이더를 움직이면 자동으로 "커스텀" 모드로 전환되어 미세 조정이 가능합니다.

## 렌즈 파라미터 교체
실제 fisheye 또는 360 카메라 데이터로 테스트하려면 `camera-360.html` 상단의 `calibrationPresets`를 수정하면 됩니다.

```js
const calibrationPresets = {
  equidistant180: {
    label: 'Equidistant 180° (기본)',
    coefficients: [k0, k1, k2, k3],
    center: [cx, cy], // 0~1 정규화
    defaultFov: 180,
    rectifiedFov: 180,
  },
  // ...
};
```

OpenCV `fisheye.calibrate` 결과 `(k0..k3, cx, cy)`을 그대로 입력하면 forward/inverse 단계가 실제 렌즈와 동일하게 작동합니다.

## 빌드 & 의존성
별도 빌드나 패키지 설치가 필요 없습니다. HTML 파일 하나로 구성되어 있으며, WebGL 및 카메라 접근을 지원하는 최신 브라우저(Chrome/Edge/Safari)면 충분합니다.
