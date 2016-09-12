# Usage

## Layout (XML)

```xml
<me.xiaobailong24.library.View.CircleProgress
    android:id="@+id/progress"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    circleprogress:color1="@android:color/holo_red_light"
    circleprogress:color2="@android:color/holo_green_light"
    circleprogress:color3="@android:color/holo_blue_light"/>
```

## Activity (Java)

```java
mProgressView.startAnim();

mProgressView.stopAnim();

mProgressView.reset();

mProgressView.setDuration();

mProgressView.setInterpolator();

mCircleProgress.setRadius();
```
