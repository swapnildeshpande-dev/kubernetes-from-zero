# Part 1: Kubernetes Pod in 90 seconds

Voice: TTSMaker, Hindi, Swara, 1x. One line per sentence, blank line between.

```
नमस्ते दोस्तों! Kubernetes Pod, सिर्फ़ नब्बे seconds में.
चलो, आपकी पहली Pod YAML, step by step लिखते हैं.
Pod, Kubernetes में चलने वाली सबसे छोटी चीज़ है.
इसके अंदर एक या ज़्यादा containers होते हैं.
और हर Pod को अपना IP address मिलता है.
हर YAML file, चार सवालों का जवाब देती है.
कौन सा version?
क्या बनाना है?
नाम क्या है?
और अंदर क्या चलेगा?
API version, v1.
kind, Pod. Capital P के साथ.
metadata के अंदर name. दो spaces अंदर.
spec के अंदर containers.
containers एक list है, इसलिए dash लगाते हैं.
फिर name और image, एक ही line में.
तीन गलतियाँ, जो सब करते हैं.
pod को छोटे p से लिखना.
dash के बाद space भूल जाना.
और image को name के नीचे align ना करना.
हमेशा दो spaces. Tab कभी नहीं.
अब इसे apply करते हैं.
kube control apply, dash f, pod dot yaml.
फिर check करो, kube control get pods से.
Running! ये रही आपकी पहली Pod.
अगले video में: Deployment.
Follow करो, ताकि Part 2 miss ना हो!
```

Title: Kubernetes Pod in 90 Seconds | Your First YAML (Hindi) #shorts
