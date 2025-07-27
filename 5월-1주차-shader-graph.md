# 결과물

- 변경전

<img width="716" alt="image" src="https://github.com/user-attachments/assets/636a73b8-3583-4d9d-963d-2eec0cf86883" />

- 변경후

<img width="716" alt="image" src="https://github.com/user-attachments/assets/c0003f37-cdbc-4689-94a3-a7977b2046d7" />

> 게임이 좀 더 입체적이고 몰입감있어짐


* * *

# 진행과정

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c9e33f9d-76bb-441e-a18b-4d14bedc783b" />

> 가운데를 제외한 가장자리를 어둡게 하는 효과

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1622b492-b9a3-44ec-b484-d25f96f71b2a" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/458765d9-4a38-4a2b-93f2-35944f1ccc4c" />

* * *


<img width="800" alt="image" src="https://github.com/user-attachments/assets/6b9d3229-faf5-40b1-89fd-73a8966ce9a0" />

> 가운데를 어둡게 하는 효과

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cd0c9de7-5448-4bc7-9016-1a7499ebb8c2" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/09d18715-74db-4ee1-8311-1f23a7634e08" />

* * *

<img width="435" alt="image" src="https://github.com/user-attachments/assets/d2e3e6db-3e3d-4cfa-9d3e-9838973b19cf" />

> 오목알 그림자 효과를 구현하다가 screen overlay 일때는 씬과 게임창이 다르게 보인다는것을 알게됨. 랜더링이슈

<img width="1304" alt="image" src="https://github.com/user-attachments/assets/4aba756a-767e-4f0c-89d8-61dffe71530b" />

> 결론: shader로 그림자 효과를 내려고 하지말자. 동적인것들을 구현하는데 시간을 좀 더 쏟아야겠다.

* * *

<img width="641" alt="image" src="https://github.com/user-attachments/assets/d164b09f-3c34-410c-8d9f-7276694e84ec" />

> unity 내부에 shadow 기능이 있는것을 알게됨! overlay된 ui 스프라이트에 적용가능하다!

<img width="372" alt="image" src="https://github.com/user-attachments/assets/57cfd533-3b5c-4f1e-a990-1b60d2703921" />

> 색상 조절도 가능함.

<img width="647" alt="image" src="https://github.com/user-attachments/assets/78da1fa3-06e0-4a75-abab-73e74c357fa9" />

이 shadow기능을 오목판에 적용해봤더니 overlay때문에 게임화면에서는 또 너무 진하게나옴. maxinum노드로 임계값을 조정함.


- 최종

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/0d2179dc-6661-48ad-ac89-8b24747eb4cf" />

* * *
