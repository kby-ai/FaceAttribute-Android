<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Attribute Analysis SDK for Android

This repository demonstrates the KBY-AI Premium Face SDK for Android, which combines 3D passive face liveness detection, face recognition, automatic face capture, and face attribute analysis in a single SDK.

- **Face liveness detection:** calculates a real-time liveness score from a single camera image.
- **Face recognition:** enrolls faces from the gallery and identifies faces from the camera in real time.
- **Automatic face capture:** checks face quality, orientation (yaw, roll, pitch), occlusion (such as a mask, sunglasses, or a hand over the face), eye closure, mouth opening, and the position of the face within the region of interest (ROI).
- **Face attribute analysis:** scores gallery images for liveness, orientation, quality, luminance, occlusion, eye closure, mouth opening, age, and gender.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Mobile) Features

  | Basic      | Standard | Premium (this repository) |
  |------------------|------------------|------------------|
  | Face Detection        | Face Detection    | <b>Face Detection</b> |
  | Face Liveness Detection        | Face Liveness Detection    | <b>Face Liveness Detection</b> |
  | Pose Estimation        | Pose Estimation    | <b>Pose Estimation</b> |
  |         | Face Recognition    | <b>Face Recognition</b> |
  |         |         | <b>68-Point Face Landmark Detection</b> |
  |         |         | <b>Face Quality Calculation</b> |
  |         |         | <b>Face Occlusion Detection</b> |
  |         |         | <b>Eye Closure Detection</b> |
  |         |         | <b>Age and Gender Estimation</b> |

### Face SDK (Mobile) Repositories

  | No.      | Repository                                                                                                | SDK Details |
  |------------------|-----------------------------------------------------------------------------------------------------------|------------------|
  | 1        | [Face Liveness Detection - Android](https://github.com/kby-ai/FaceLivenessDetection-Android)              | Basic SDK |
  | 2        | [Face Liveness Detection - iOS](https://github.com/kby-ai/FaceLivenessDetection-iOS)                      | Basic SDK |
  | 3        | [Face Recognition + Face Liveness Detection - Android](https://github.com/kby-ai/FaceRecognition-Android) | Standard SDK |
  | 4        | [Face Recognition + Face Liveness Detection - iOS](https://github.com/kby-ai/FaceRecognition-iOS)                                   | Standard SDK |
  | 5        | [Face Recognition + Face Liveness Detection - Flutter](https://github.com/kby-ai/FaceRecognition-Flutter)                           | Standard SDK |
  | 6        | [Face Recognition + Face Liveness Detection - Ionic Cordova](https://github.com/kby-ai/FaceRecognition-Ionic-Cordova)              | Standard SDK |
  | 7        | [Face Recognition + Face Liveness Detection - React Native](https://github.com/kby-ai/FaceRecognition-React-Native)                 | Standard SDK |
  | ➡️        | <b>[Face Attribute - Android](https://github.com/kby-ai/FaceAttribute-Android)</b>                        | <b>Premium SDK</b> |
  | 9        | [Face Attribute - iOS](https://github.com/kby-ai/FaceAttribute-iOS)                                       | Premium SDK |
  | 10        | [Face Attribute - Flutter](https://github.com/kby-ai/FaceAttribute-Flutter)                               | Premium SDK |

> Looking for the server version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the APK

### Google Play

<a href="https://play.google.com/store/apps/details?id=com.kbyai.faceattribute" target="_blank">
  <img alt="Get it on Google Play" src="https://user-images.githubusercontent.com/125717930/230804673-17c99e7d-6a21-4a64-8b9e-a465142da148.png" height=80/>
</a>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=-WiAethTacc) to see it in action.

[![Android face attribute analysis demo video](https://img.youtube.com/vi/-WiAethTacc/0.jpg)](https://www.youtube.com/watch?v=-WiAethTacc)

## Screenshots

<p float="left">
  <img alt="Android face attribute analysis screenshot 1" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/8357b81f-757f-4300-a913-94e5530108b4" width=240/>
  <img alt="Android face attribute analysis screenshot 2" src="https://user-images.githubusercontent.com/125717930/235572299-23989a6e-d6cc-41d3-b75c-a235018ee464.png" width=240/>
  <img alt="Android face attribute analysis screenshot 3" src="https://user-images.githubusercontent.com/125717930/235572304-41714fd2-b117-4bcf-999d-32c6d5c1a0c5.png" width=240/>
</p>

<p float="left">
  <img alt="Android face attribute analysis screenshot 4" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/0fc2851d-ccb3-4473-9748-83e025eb8409" width=240/>
  <img alt="Android face attribute analysis screenshot 5" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/6ee607b9-dc11-4ac6-8481-27357357b630" width=240/>
  <img alt="Android face attribute analysis screenshot 6" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/75dbda2c-729a-4823-a18f-30301257b84a" width=240/>
</p>

<p float="left">
  <img alt="Android face attribute analysis screenshot 7" src="https://user-images.githubusercontent.com/125717930/235573436-6944cd3b-3b93-404d-b8c7-c02fc83d4bdc.png" width=240/>
  <img alt="Android face attribute analysis screenshot 8" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/515157bd-39ab-4a94-a54c-b2224d69b9fc" width=240/>
  <img alt="Android face attribute analysis screenshot 9" src="https://github.com/kby-ai/FaceAttribute-Android/assets/125717930/b1f64dba-7b58-4385-939d-949fb4be4d66" width=240/>
</p>

## SDK License

This SDK requires a license for each application ID.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceAttribute-Android/blob/db2f1134af4ce947c318d5213f1b1e703c400dbf/app/src/main/java/com/kbyai/faceattribute/MainActivity.kt#L33-L43

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### 1. Setup

- Copy the SDK (`libfacesdk` folder) to the root folder of your project.

- Add the SDK to your project in `settings.gradle`.
  ```bash
  include ':libfacesdk'
  ```

- Add the dependency to your `build.gradle` file.
  ```bash
  implementation project(path: ':libfacesdk')
  ```

### 2. Initializing the SDK

**Step 1**

  Activate the SDK with the license key you received.
  ```kotlin
    FaceSDK.setActivation("...")
  ```
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

  After activation, initialize the SDK.
  ```kotlin
  FaceSDK.init(getAssets());
  ```
  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 3. SDK Classes

  - FaceBox

    The output of the face detection function. It is also used as input when creating templates.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Face rectangle        | int    | x1, y1, x2, y2 |
    | Face angles (-45 ~ 45)        | float    | yaw, roll, pitch |
    | Liveness score (0 ~ 1)        | float    | liveness |
    | Face quality (0 ~ 1)        | float    | face_quality |
    | Face luminance (0 ~ 255)       | float    | face_luminance |
    | Face occlusion (0 ~ 1)       | float    | face_occlusion |
    | Eye closure (0 ~ 1)       | float    | left_eye_closed, right_eye_closed |
    | Mouth opening (0 ~ 1)       | float    | mouth_opened |
    | Age, gender        | int    | age, gender |
    | 68-point facial landmarks        | float[]    | landmarks_68 |

    > 68-point facial landmarks

    <img alt="68-point facial landmark diagram" src="https://user-images.githubusercontent.com/125717930/235560305-ee1b6a39-5dab-4832-a214-732c379cabfd.png" width=500/>

  - FaceDetectionParam

    The input parameter for face detection. It enables optional checks for face liveness, eye closure, facial occlusion, mouth opening, and age and gender.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Check liveness        | boolean    | check_liveness |
    | Check eye closure        | boolean    | check_eye_closeness |
    | Check face occlusion        | boolean    | check_face_occlusion |
    | Check mouth opening        | boolean    | check_mouth_opened |
    | Estimate age, gender        | boolean    | estimate_age_gender |

### 4. SDK APIs

#### Face Detection

  A single function detects faces and returns face liveness, face orientation (yaw, roll, pitch), face quality, facial occlusion, eye closure, mouth opening, age, gender, and facial landmarks.

  Example:

  ```kotlin
  FaceSDK.faceDetection(bitmap, param)
  ```

  It takes a `Bitmap` and a `FaceDetectionParam` that selects which checks to run.

  It returns a list of `FaceBox` objects.

#### Create Templates

  This function creates a face template from a `Bitmap`. Use the template to verify a person's identity.

  ```kotlin
  byte[] templates = FaceSDK.templateExtraction(bitmap, faceBox);
  ```

  It takes a `Bitmap` and a `FaceBox`.

  It returns the template as a byte array.

#### Calculate Similarity

  The `similarityCalculation` function compares two face templates.

  ```kotlin
  float similarity = FaceSDK.similarityCalculation(templates1, templates2);
  ```

  It returns a similarity score that indicates how likely it is that both templates belong to the same person.

#### Convert YUV to Bitmap

  Camera frames are typically in YUV format. Use `yuv2Bitmap` to convert a YUV frame to a `Bitmap`:
  ```kotlin
  Bitmap bitmap = FaceSDK.yuv2Bitmap(nv21, image.getWidth(), image.getHeight(), 7);
  ```
  The parameters are:

1. The NV21 byte array containing the YUV data.

  2. The width of the YUV frame.
  3. The height of the YUV frame.

  4. The conversion mode, which depends on the camera orientation.

  Use this chart to choose the conversion mode:
  ```kotlin
  1        2       3      4         5            6           7          8

  888888  888888      88  88      8888888888  88                  88  8888888888
  88          88      88  88      88  88      88  88          88  88      88  88
  8888      8888    8888  8888    88          8888888888  8888888888          88
  88          88      88  88
  88          88  888888  888888
  ```
