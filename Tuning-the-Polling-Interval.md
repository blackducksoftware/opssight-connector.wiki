## Polling Interval

For fast annotation of scanned pods/images, you can change OpsSight's polling interval (i.e. the rate at which the Perceiver components talk to Perceptor).  To do this, modify the `AnnotationIntervalSeconds` parameter to the desired amount (i.e. 5 seconds).
```
{"PerceptorHost": "opssight-core","PerceptorPort": "3001","AnnotationIntervalSeconds": "30","DumpIntervalMinutes": "30","Port": "3002","LogLevel": "info"}
```

and then restart your OpsSight pods.