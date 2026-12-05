# Part 3: Kubernetes Service

**Length:** 49 s (8 s face hook + 41 s explainer)

## Hook (face to camera)
- "App RUNNING tha… koi ACCESS nahi kar pa raha tha!"
- "Meri EK galti… aur app BAND ho gaya!"
- "Ye galti INITIAL level pe har banda karta hai!"

## Voice-over
1. Problem? Pod ka IP har restart pe badal jata hai.
2. Solution: Kubernetes Service. Ek fixed IP, aur ek naam.
3. Service, Pods ko label se dhundhta hai.
4. Spec mein teen bhai: Type, Selector, Ports. T, S, P!
5. Port, Service ka darwaza hai. Target port, Pod ka darwaza.
6. Meri galti? Target port 9090 likh diya, jabki nginx 80 pe chalta hai. Connection refused!
7. Endpoints none? To label galat. Endpoints hain, par connect nahi? To port galat.
8. YAML chahiye? Comment karo SVC. Follow karo, Part 4 mein Secrets!

Note: strictly, a Pod's IP changes when the Pod is **recreated** (rollout, node failure,
scaling), not when a container inside it restarts.
