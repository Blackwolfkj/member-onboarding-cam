# member-onboarding-cam

A guided capture screen that coaches the member into a good enrolment photo before saving them.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Tap *Start enrolment*, follow the oval, then fill in the name and the desk plan on the review panel.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.

MIT.
