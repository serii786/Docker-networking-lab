# Docker Networking Interview Questions

Q1: Docker ke network drivers konsay hn?
Ans: Bridge, Host, None, Overlay, Macvlan

Q2: Default bridge aur custom bridge me kya farq ha?
Ans: Default me naam se ping nahi hota, custom me hota ha.

Q3: Host network kab use karte hn?
Ans: Jab container ko host ka hi IP aur port chahiye ho.

Q4: None network kya ha?
Ans: Container bilkul isolate, koi internet nahi.

Q5: Do alag network wale container baat kaise karenge?
Ans: docker network connect se ek ko dusre network se jod kar.
