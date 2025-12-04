# LangGraph 

Langchain 에 의해 개발된 프레임워크로 LLM 을 통합하는 어플리케이션들의 제어흐름을 관리하기 위한 도구임. 

## Langchain 과는 어떤 점이 다르냐? 
LanChain 은 model 과 다른 컴포넌트들 간의 상호작용하는 표준 인터페이스를 제공한다. 
이는 retrieval, LLM call, tool call 을 하는데 유용하다. 
LangChain 에서 만든 클래스들은 LangGraph 에서 사용될 수 있지만 반드시 사용할 필요는 없다. 

package 는 서로 다르며 격리하는데 사용될 수 있지만, 결국에는 온라인에서 찾는 모든 리소스들은 두 패키지를 함께 사용하기마련

## LangGraph 를 사용해야하는 때는? 

AI application 을 디자인할 때 근본적인 "control vs freedom" 에 대한 trade-off 를 직면하게 된다. 

Freedom ; LLM 에게 창의적일 수 있는, 예상치 못한 문제를 해결할 수 있는 여지를 줌. 
Control ; 예측가능한 행동을 보장하고 guardrail 을 유지할 수 있게 함. 

smolagents 에서 다뤘던 Code Agents 는 매우 free 하다. 한 action step 에서 여러 도구들을 호출할 수 있고, tool 을 스스로 만들 수도 있다. 
그러나 이 행동은  일반적인 json 을 이용해서 동작하는 agent 에 비해 예측 하기 어렵고 제어하기 어렵게 만들 수 도 있다. 

LangGraph 는 스펙트럼의 다른 끝에 있다. 만들고자 하는 agent 의 실행에 대해 제어하고자 할 때 더 빛나는 프레임워크다. 
LLM 의 힘을 이용하면서도 동시에, 예측가능한 프로세스를 따르는 어플리케이션을 만드는 도구가 되어준다. 

간단히 말해서, 특정한 방식으로 조율될 필요있는 여러 단계가 필요하고 각 단계마다 결정이 필요한 어플리케이션이라면, LangGraph 가 그런 틀을 제공해줄 것이다. 

LangGraph 는 다음과 같은 상황에 적합하다. 

* 명시적 흐름 제어가 필요한 Multi-step reasoning processes
* 단계 사이에서 상태 지속성이 필요한 애플리케이션
* AI 기능과 결정적인 로직을 결합하는 시스템 
* 사람이 개입해야하는 workflow
* 여러 component 들이 함께 동작하는 복잡한 agent architecture


core 에서 LangGraph 는 directed graph 구조로 어플리케이션의 흐름을 정의한다. 

* Nodes ; LLM 호출, tool 사용, 판단하기 같은 개별적인 처리 단계.
보통 python function. state 을 input 으로 받아서 state 을 output 으로 출력함. 
```python
def node_1(state):
    print("---Node 1---")
    return {"graph_state": state['graph_state'] +" I am"}

def node_2(state):
    print("---Node 2---")
    return {"graph_state": state['graph_state'] +" happy!"}

def node_3(state):
    print("---Node 3---")
    return {"graph_state": state['graph_state'] +" sad!"}
```

* Edges ; step 간의 가능한 transition 을 정의

```python
import random
from typing import Literal

def decide_mood(state) -> Literal["node_2", "node_3"]:
    
    # Often, we will use state to decide on the next node to visit
    user_input = state['graph_state'] 
    
    # Here, let's just do a 50 / 50 split between nodes 2, 3
    if random.random() < 0.5:

        # 50% of the time, we return Node 2
        return "node_2"
    
    # 50% of the time, we return Node 3
    return "node_3"

```

* State ; 유저가 정의하고 관리하며, 실행 중에 node 간에 전달된다. 다음에 어떤 노드를 실행할지 결정할 때 참조하는 것은 이 현재 상태다.
그러므로 의사결정 과정에 필요한 모든 데이터를 담을 수 있도록 주의깊게 설계되어야함. 

```python
from typing_extensions import TypedDict

class State(TypedDict):
    graph_state: str
```


## Langfuse

에이전트는 본질적으로 예측하기 어렵고 내부 상태를 들여다보기 힘들다. 이러한 문제를 보다 쉽게 해결하기 위해 Langfuse 같은 관측 도구를 사용해 에이전트를 추적하고 모니터링할 수 있다.
Langfuse 는 예를 들면 프로메테우스나 그라파나 같은 모니터링 툴처럼 LLM 앱을 위한 datadog 인 셈임. 

* Tracing: 에이전트가 어떤 순서로 도구를 썼고, 각 단계가 몇 초 걸렸는지 타임라인으로 보여줌.
* Debugging: 에이전트가 왜 엉뚱한 대답을 했는지, 프롬프트가 중간에 어떻게 꼬였는지 역추적.
* Cost Management: 이번 달에 OpenAI API 비용이 왜 이렇게 많이 나왔는지 (토큰 사용량) 분석.

이렇게 데이터를 기록하기 때문에 finetuning 을 할때 적절한 데이터셋을 추려내는 용도로도 사용된다. 
예를 들면 다음과 같은 개발과정을 거칠 수도 있다. 

1. 계측 (Logging): Langfuse를 켜놓고 에이전트를 막 돌립니다. (로그가 쌓임)
2. 평가 (Scoring): 쌓인 로그 중에 에이전트가 대답을 기가 막히게 잘한 케이스와 완전 망한 케이스를 사람이 보고 점수를 매깁니다. (Langfuse 대시보드에서 가능)
3. 데이터셋 추출: "점수 5점 만점짜리 대화"만 필터링해서 내보내기(Export) 합니다.
4. Fine-tuning: 그 데이터를 가지고 다른 도구(OpenAI Fine-tuning API, Hugging Face 등)로 가서 모델을 학습시킵니다.
