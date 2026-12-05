# Part 2: Kubernetes Deployment in 90 seconds

Voice: TTSMaker, Hindi, Swara, 1x. One line per sentence, blank line between.

```
Kubernetes Deployment, सिर्फ़ नब्बे seconds में.
ये Part 2 है. Pod वाला video नहीं देखा? पहले Part 1 देखो.
अकेला Pod कमज़ोर होता है. वो बंद हुआ, तो गया.
Deployment एक manager है.
आप जितने Pods माँगो, उतने हमेशा running रखता है.
spec याद रखने की एक trick है. R, S, T.
Replicas. कितने Pods?
Selector. कौन से Pods?
Template. हर Pod कैसा दिखेगा?
API version, apps slash v1. kind, Deployment.
metadata के अंदर इसका name दो.
spec के अंदर, R. replicas, तीन.
S. selector, app web label वाले Pods ढूँढता है.
T. template आपका Pod ही है, same label के साथ.
फिर containers, बिल्कुल Part 1 जैसे.
Apply करो. तीन Pods running.
अब एक Pod delete करते हैं.
Deployment तुरंत नया Pod बना देता है.
तीन गलतियाँ, जो मैंने सीखते वक़्त कीं.
apps slash v1 की जगह, सिर्फ़ v1 लिखना.
selector और template के labels, match ना होना.
और Pod का spec, template के बाहर लिख देना.
अगले video में: Service.
Follow करो, ताकि Part 3 miss ना हो!
```

Title: Kubernetes Deployment in 90 Seconds | The R-S-T Trick (Hindi) #shorts
