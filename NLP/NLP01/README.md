# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 정다희
- 리뷰어 : 정민경


# PRT(Peer Review Template)
- [V]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**

  <img width="307" height="214" alt="image" src="https://github.com/user-attachments/assets/b3335d1d-d7f5-4c8f-a5ca-2873fcb410a9" />

      끝까지 잘 돌아갔고 결과도 다 나왔어요!

      A(0.8551), B(0.8529), C(0.8552), D(0.8658) 다 80% 넘겼고 조각 비교 출력까지 확인됐습니다.
    
- [V]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**


  <img width="560" height="274" alt="image" src="https://github.com/user-attachments/assets/86abf2a5-ff8a-4384-b69d-6715e8731cf7" />


       sp_tokenize()(문장 인코딩·패딩·vocab 사전 구성)랑 Model.forward()(max(dim=1)로 시퀀스 특징을 뽑는 부분)라고 봤어요
       sp_tokenize() 상단에 바꾼 이유를 미리 메모해 둔 덕분에 어떤 부분이 수정됐고 전체 흐름이 어떻게 이어지는지 파악하기 좋았습니다!
       Model.forward()도 단계별 인라인 주석이 깔끔하게 달려 있어서 코드 흐름을 따라가기 수월했어요!
       추가로 vocab_file 라인 순서가 ID랑 1:1로 맞는 전제나 padding_idx=0 설명까지 docstring으로 한 줄 더해지면 더 탄탄할 것 같습니다
        
- [V]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
    <img width="504" height="226" alt="image" src="https://github.com/user-attachments/assets/45d3fd4c-12ec-489d-951e-bfd19399212b" />


       MeCab -r /dev/null 옵션 넣은 거랑 실험 C에서 vocab 3000/4000/6000 돌려본 기록이 남아서 좋았어요.
       다만 실험 C 제목은 4000인데 코드가 6000으로 돼 있어서 그 부분만 맞춰두면 깔끔할 듯합니다
        
- [V]  **4. 회고를 잘 작성했나요?**

  <img width="580" height="308" alt="image" src="https://github.com/user-attachments/assets/00fc8dc3-f159-4dd4-ba58-7a22a30af449" />

       최고(MeCab)·최저(BPE 8000)랑 조각 차이(돋보였+다 vs 돋보+였다) 짚은 건 좋았는데,
       배운 점/아쉬운 점 정리랑 전체 흐름도(그래프)는 아직 안 보여서 이 부분만 추가되면 좋을것같습니다
        
- [V]  **5. 코드가 간결하고 효율적인가요?**
    <img width="743" height="315" alt="image" src="https://github.com/user-attachments/assets/ab506808-912e-459d-98f0-56057f230b77" />
  
      실험 A~D 학습·평가 루프가 계속 반복되고, 상단에 import torchfrom~나 vocab_size = 8000 처럼 붙어 있는 줄이 몇 군데 보여요.
      함수로 한 번 묶고 줄바꿈만 정리해도 훨씬 깔끔해질 것 같습니다


# 회고(참고 링크 및 코드 개선)
```
# 리뷰어의 회고를 작성합니다.
# 코드 리뷰 시 참고한 링크가 있다면 링크와 간략한 설명을 첨부합니다.
# 코드 리뷰를 통해 개선한 코드가 있다면 코드와 간략한 설명을 첨부합니다.
```
