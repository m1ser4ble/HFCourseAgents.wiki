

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


### Cot, ReAct

ReAct; Reasoning + Act 로 reasoning 과 tool 사용(act) , 결과 관측(observation) 의 interation 을 통해 문제를 해결하는 형태
Cot ; Chain of Thoughts 로 Reasoning 의 iteration 으로 문제를 해결하는 형태. 


### Action

Type of Actions ; 
* JSON Agent;  취하는 액션이 json format 으로 명세됨. 
* Code Agent; agent 는 code block 을 작성하고 외부에서 그 코드를 해석함. 예를 들면 python code block 작성
* Function calling Agent ; JSON Agent 의 subcategory 로서, 각 action 에 대한 새로운 메시지를 생성하도록 fine-tune 되었음. 

#### The Stop and Parse Approach

1. 구조화된 형식으로 생성; 
에이전트는 수행하려는 액션을 미리 정해진 명확한 형식(JSON 또는 코드)으로 출력한다.
2.	추가 생성 중단
액션을 정의하는 텍스트가 출력되면 LLM은 더 이상 토큰을 생성하지 않는다.
이는 불필요하거나 잘못된 출력이 추가로 생성되는 것을 방지한다.
3.	출력 파싱
외부 파서가 해당 형식화된 액션을 읽고, 어떤 Tool을 호출해야 하는지 판단하며, 필요한 파라미터를 추출한다.


Code Agent 가 지니는 장점

*  Expressiveness: Code can naturally represent complex logic, including loops, conditionals, and nested functions, providing greater flexibility than JSON.
* Modularity and Reusability: Generated code can include functions and modules that are reusable across different actions or tasks.
* Enhanced Debuggability: With a well-defined programming syntax, code errors are often easier to detect and correct.
* Direct Integration: Code Agents can integrate directly with external libraries and APIs, enabling more complex operations such as data processing or real-time decision making.


Observations are how an Agent perceives the consequences of its actions.


# Multi-Agent Systems

단일 에이전트도 많은 일을 할 수 있지만, 하나의 에이전트에 너무 많은 도구와 책임을 부여하면 혼란스러워하거나 비효율적으로 작동할 수 있습니다. **다중 에이전트 시스템(Multi-Agent Systems)**은 작업을 전문화된 여러 에이전트에게 분산시켜 이러한 문제를 해결합니다.

이 시스템에서는 다음과 같은 구조를 가질 수 있습니다:

관리자 에이전트 (Manager Agent): 작업을 계획하고 다른 에이전트들에게 하위 작업을 위임(delegate)합니다.

전문가 에이전트 (Specialist Agents): 웹 검색, 코드 실행, 이미지 생성 등 특정 작업 수행에 집중합니다.

smolagents에서 다중 에이전트 시스템을 구축하는 핵심은 **에이전트 안에 에이전트를 넣는 것(nesting agents)**입니다. 즉, 한 에이전트가 다른 에이전트를 마치 '도구'처럼 호출하여 사용합니다.

이렇게 orchestrator agent 를 둠으로써 task 와 도구들을 분산시킬 수 있음. 



