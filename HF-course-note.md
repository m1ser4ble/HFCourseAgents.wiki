

# Unit1 

### Agents 

유저가 제시한 목표를 달성하기 위해 AI model 을 이용해서 환경과 상호작용하는 시스템. 
reasoning, planning, execution of actions 로 구성됨. 

결국 AI model 이 brain 역할을 하고, body 는 tool 들로 구성되는데, 어떤 도구가 있느냐에 따라 수행범위도 달라질것. 예를 들면, 사람에게는 wing 이 없으니 fly 가 불가능. 


### LLM 

#### Chat-Templates

model 과 user 간의 대화는 chat template 의 형태로 변환이 되어 single prompt 가 된다. 

Base Model; 다음 토큰을 예측하기 위해 raw text data 로 훈련됨. 
Instruct Model ; 대화에 참여하고 지시에 따르기 위해 fine tune 됨. 

SmolLM2-135M is a base model, while SmolLM2-135M-Instruct is its instruction-tuned variant.

base model 이 instruct model 처럼 행동하도록 하려면, 모델이 이해할 수 있는 일관된 방식으로 prompt 를 포매팅 해야함. 그 포매팅이 chat template

ChatML 은 확실한 role indicator (system,user,assistant) 로 대화를 구조화하는 템플릿의 일종. 

* system; 너는 10년차 소프트웨어 엔지니어야 따위의 시스템 프롬프트
* user; user chat
* assistant; llm chat

base model 이 다른 chat template 으로 fine tune 될 수 있다는 게 중요하다. 그러므로 instruct model 을 사용할 때 적절한 chat template 을 사용해야한다. 
