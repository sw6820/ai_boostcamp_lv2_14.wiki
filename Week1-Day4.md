팀 NLP 14조 Week1 Day4
===
## 목차



## 회의 일자
- 09월 09일

## 팀원
- T2120 신원지
- T2053 김종현
- T2090 박아멘
- T2044 김연주
- T2075 문석암
- T2078 박마루찬
- T2082 박별이

---

## 강의 진도 


|   월   |   화   |   수   |  목  |  금  |
| :----: | :----: | :----: | :--: | :--: |
| Part 1 | Part 2 |  Part 3|      |      |

## 피어 세션



### Day3 과제
- subword tokenizing 추가된 # 전처리 문제
- RNN 구조


### 남은 일정 계획
#### 목 
- 개인적으로 선택 과제 3 마무리 하기!
- 논문 4시 (Word2Vec)
- 멘토링 5시 
    - 질문 사항
    - perplexity (ppl), repackage_hidden
    - dropout을 적용하는 곳. hidden과 encoding 이후의 값, decoding 직전이라 하면 뭔가 더 있는가?
    - 조화평균을 score을 위해 사용하는 경우가 많은데 BLEU는 score에 기하평균을 쓴다. 이유는?
    - subword tokenizing 추가된 # 전처리 문제
    - RNN 구조


### 멘토링

#### perplexity
- entropy의 exponent
- perplexity 값이 작다 
= 예측값 `q(x)` 와 정답분포 `p(x)`가 가깝다 
= `q(x)`로 `p(x)`를 표현하는 데 필요한 정보량이 적다


#### repackage_hidden
- batch 단위로 hidden layer gradient를 끊어서 계산하기 위해 사용(bptt)
 
#### Dropout

#### BLEU
- 논문에도 이유가 설명되어 있지 않음

#### torch.rnn num_layer = 2
- 각자 pytorch rnn 코드 뜯어보기