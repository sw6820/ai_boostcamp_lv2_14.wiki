팀 NLP 14조 Week1 Day3
===
## 목차

- [강의 진도](#강의-진도)
- [피어 세션](#피어-세션)
	- [Day2 과제](#day2-과제)
		- [repackage_hidden 에 대한 의문점](#repackage_hidden-에-대한-의문점)
		- [Perplexity(PPL)가 의미하는 것?](#perplexityppl가-의미하는-것)
		- [과연 소설 Gen 등의 여러 모델은 평가의 기준은 어떨까?](#과연-소설-gen-등의-여러-모델은-평가의-기준은-어떨까)
		- [Test 진행할 때 input 값의 차원의 수](#test-진행할-때-input-값의-차원의-수)
	- [남은 일정 계획](#남은-일정-계획)
		- [목](#목)


## 회의 일자
- 09월 08일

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

### Day2 과제

#### repackage_hidden 에 대한 의문점
```
- gradient vanishing/exploding을 방지하기 위한 것인지?
- repackaging 하지 않는다면 생길 수 있는 문제점 or 하지 않아도 되는 경우
- 내일 멘토님께 질문
```
    
#### Perplexity(PPL)가 의미하는 것?

- ![](https://i.imgur.com/yuL4gwO.png)


#### 과연 소설 Gen 등의 여러 모델은 평가의 기준은 어떨까?

- 아무래도 모든 supervised로 진행할 때 사람의 평가 기준이 없을 수 가 없다.


#### Test 진행할 때 input 값의 차원의 수

- 애초에 입력이 1,1이다.
- 그럼 입력이 더 많아지면, 모델의 output에 view(-1,model.ntoken)을 안해주면 문제가 생기는가?


### 남은 일정 계획
#### 목 
- 개인적으로 선택 과제 3 마무리 하기!
- 논문 4시 (Word2Vec)
- 멘토링 5시 
    - 질문 사항
    - perplexity (ppl), repackage_hidden
    - dropout을 적용하는 곳. hidden과 encoding 이후의 값, decoding 직전이라 하면 뭔가 더 있는가?
    - 조화평균을 score을 위해 사용하는 경우가 많은데 BLEU는 score에 기하평균을 쓴다. 이유는?