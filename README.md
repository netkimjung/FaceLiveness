# FaceLiveness

CameraX와 ML Kit 얼굴 인식으로 **사진이 아닌 실제 사용자인지 확인(Liveness Check)** 하는 화면을 구현한 개인 연습용 Android 프로젝트입니다.

## 주요 기능

### 1. 단계별 얼굴 동작 인증
전면 카메라로 얼굴을 인식한 뒤, 안내에 따라 동작을 수행하면 단계별로 진행됩니다.

| 단계 | 조건 | 진행률 |
|---|---|---|
| 얼굴 인식 | 화면에 얼굴이 감지됨 | 25% |
| 왼쪽 눈 깜빡임 | 한쪽 눈만 감음 (눈 뜸 확률 기준) | 50% |
| 오른쪽 눈 깜빡임 | 반대쪽 눈만 감음 | 75% |
| 웃기 | 웃음 확률 0.8 초과 | 100% |

- 도중에 얼굴이 사라지면 처음 단계로 돌아갑니다.

### 2. 얼굴 가이드 오버레이
- 감지된 얼굴 위치·크기에 맞춰 베지에 곡선(`cubicTo`)으로 얼굴 윤곽 가이드를 그림
- `PorterDuff` 마스크로 얼굴 영역만 밝게 표시
- `PathMeasure` + `ValueAnimator`로 윤곽선을 따라 진행률을 애니메이션

### 3. 모듈 분리
- `face_recognition` 라이브러리 모듈: 카메라 권한, CameraX 미리보기/분석, ML Kit 얼굴 분석 로직
- `app` 모듈: 화면(UI)과 오버레이 뷰
- 앱은 `FaceAnalyzerListener` 콜백으로만 인식 결과를 받음

## 기술 스택
- Kotlin, Android SDK (minSdk 28 / targetSdk 33), ViewBinding
- [Modularization](https://developer.android.com/topic/modularization)
- [CameraX](https://developer.android.com/training/camerax) (Preview, ImageAnalysis)
- [ML Kit Face Detection](https://developers.google.com/ml-kit/vision/face-detection)
- [Runtime Permission](https://developer.android.com/training/permissions/requesting)
- Custom View: [Paint](https://developer.android.com/reference/android/graphics/Paint), [Path](https://developer.android.com/reference/android/graphics/Path), [PathMeasure](https://developer.android.com/reference/android/graphics/PathMeasure)

## 실행 환경
- Android Studio, Gradle JDK 17
- Android Gradle Plugin 7.3.1 / Gradle 7.4
- 전면 카메라가 있는 실제 기기에서 테스트하는 것을 권장합니다.
