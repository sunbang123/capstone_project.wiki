# 결과물

- 변경전

<img width="716" alt="image" src="https://github.com/user-attachments/assets/fba58a26-faed-4573-8c20-10e45e862b02" />

- 변경후

<img width="716" alt="image" src="https://github.com/user-attachments/assets/0e1b91fd-b9bc-4c21-adde-6600d0f1aa42" />

> 게임이 좀 더 입체적이고 몰입감있어짐


* * *

# 진행과정

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cbc37de2-0705-4005-9535-8e1ff8c25968" />

> 가운데를 제외한 가장자리를 어둡게 하는 효과

<img width="800" alt="image" src="https://github.com/user-attachments/assets/075a23e0-b6c4-4e0d-9a40-f736cdf808c9" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c248452d-34ec-413d-9b72-b9125330918e" />

* * *


<img width="800" alt="image" src="https://github.com/user-attachments/assets/6b9d3229-faf5-40b1-89fd-73a8966ce9a0" />

> 가운데를 어둡게 하는 효과

<img width="800" alt="image" src="https://github.com/user-attachments/assets/07327357-a2cf-4811-8664-d0d086ef625a" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/0a5e148e-9b08-44c8-beef-365dd49dde30" />

* * *

<img width="435" alt="image" src="https://github.com/user-attachments/assets/82acfa61-52ac-4498-b855-ed461fb33ce3" />

> 오목알 그림자 효과를 구현하다가 screen overlay 일때는 씬과 게임창이 다르게 보인다는것을 알게됨. 랜더링이슈

<img width="1304" alt="image" src="https://github.com/user-attachments/assets/c88a9915-386c-4f0c-a8e2-55f174fcf191" />

> 결론: shader로 그림자 효과를 내려고 하지말자. 동적인것들을 구현하는데 시간을 좀 더 쏟아야겠다.

* * *

<img width="641" alt="image" src="https://github.com/user-attachments/assets/9a2f1f88-d0af-46f7-8542-a169ae8212e5" />

> unity 내부에 shadow 기능이 있는것을 알게됨! overlay된 ui 스프라이트에 적용가능하다!

<img width="372" alt="image" src="https://github.com/user-attachments/assets/16b12f63-9338-4cda-bf33-61242609de15" />

> 색상 조절도 가능함.

<img width="647" alt="image" src="https://github.com/user-attachments/assets/32e6ddd5-321c-4cd4-a1a0-86ae64a81d47" />

이 shadow기능을 오목판에 적용해봤더니 overlay때문에 게임화면에서는 또 너무 진하게나옴. maxinum노드로 임계값을 조정함.


- 최종

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/d03c622e-f05b-4f9b-b405-43913c78f133" />

* * *
