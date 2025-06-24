## 이전에 Orbit을 채택했던 이유

홍익열공이 앱에서는 MVVM -> MVI로 리팩터링하면서 Orbit 라이브러리를 사용하여 MVI를 구현해왔습니다.
Orbit을 사용하면서 얻은 장점은 다음과 같습니다.

### 1. 훌륭한 MVI 아키텍쳐 구현 유도

[Orbit](https://orbit-mvi.org/)은 MVI 아키텍쳐 패턴을 쉽게 구현할 수 있도록 도와주는 라이브러리입니다.
마치 Dagger의 가파른 러닝 커브를 해결하기 위해 Hilt를 사용하며 쉽게 DI를 구현할 수 있던 것처럼
Orbit은 제시하는 코드베이스만 따라가면 자연스럽게 MVI 구현이된다는 장점이 있습니다.

```kotlin
// CalculatorContract.kt
data class CalculatorState(
    val total: Int = 0
)

sealed class CalculatorSideEffect {
    data class Toast(val text: String) : CalculatorSideEffect()
}
```

위처럼 뷰모델에서 사용될 UI State와 SideEffect를 정의 하고

```kotlin
class CalculatorViewModel: ContainerHost<CalculatorState, CalculatorSideEffect>, ViewModel() {

    // Include `orbit-viewmodel` for the factory function
    override val container = container<CalculatorState, CalculatorSideEffect>(CalculatorState())

    fun add(number: Int) = intent {
        postSideEffect(CalculatorSideEffect.Toast("Adding $number to ${state.total}!"))

        reduce {
            state.copy(total = state.total + number)
        }
    }
}
```

뷰모델에서 `ContainerHost<STATE, SIDE_EFFECT>` 인터페이스를 구현하면 준비가 끝납니다.

```kotlin
@Composable
fun SomeScreen(viewModel: SomeViewModel) {
    val state by viewModel.collectAsState()
  
    viewModel.collectSideEffect {
        when(it) {
            ...
        }
    }

    SomeContent(
        state = state
    )
}
```

컴포즈 환경에서도 생명주기에 맞춰 `State`나 `SideEffect`를 구독할 수 있게끔 미리 확장함수가 구현되어 있습니다.

> 다시한번 정리하자면 **Orbit이 요구하는 틀만 만족한다면 MVI에 대해서 잘모르는 개발자가 개발하더라도 충분히 MVI가 구현이 된다는겁니다.**
(MVI를 전혀 모름에도 경험하고 싶었던 저와 동료개발자에게 매력적인 조건으로 다가왔습니다.)


### 2. 아름다운 코드 가독성

`State`를 `sealed interface`로 구현하는 상황은 종종 있습니다.
대개는 StateFlow로 상태를 관리하는데, 상태를 갱신시키려면 다음과 같이 캐스팅을 해서 써야한다는 단점이 있습니다.

```kotlin
// 출처: DroidKnights-2025/app
fun toggleBookmark() {
        val uiState = sessionUiState.value // 지역변수로 StateFlow 값 저장
        if (uiState !is SessionDetailUiState.Success) {
            return
        }
        
        // 이 아래부터는 Smart Casting이 적용되어 SessionDetailUiState.Success로 취급이 됩니다.
        viewModelScope.launch {
            val bookmark = uiState.bookmarked
            bookmarkSessionUseCase(uiState.session.id, !bookmark)
            _sessionUiEffect.value = SessionDetailEffect.ShowToastForBookmarkState(!bookmark)
        }
    }
```

이러한 타입을 확인하는 보일러플레이트 코드는 Orbit의 `runOn`을 사용하여 다음과 같이 아름답게 사용이 가능합니다.

```kotlin
fun toggleBookmark() = intent {
    runOn<SessionDetailUiState.Success> { currentState ->
        val bookmark = currentState.bookmarked
        bookmarkSessionUseCase(currentState.session.id, !bookmark)

        // 상태 변경
        reduce { currentState.copy(bookmarked = !bookmark) }

        // 사이드이펙트 발생
        postSideEffect(SessionDetailEffect.ShowToastForBookmarkState(!bookmark))
    }
}
```

> 이처럼 Orbit은 가독성 관련 코드가 매우 잘되어 있기에 개발자로 하여금 혹할 수밖에 없습니다. 😀

<br>



## Orbit을 제거하기로 결정한 이유


### 1. 결국에 서드파티 라이브러리

Orbit은 결국 프로젝트에 서드파티 라이브러리를 추가하게 만듭니다.
물론 서드파티 라이브러리의 사용이 반드시 잘못된 것은 아니며, 적절히 활용하면 개발 생산성을 높이는 데 큰 도움이 됩니다. Orbit 역시 상태 관리를 단순화하고 생산성을 향상시키는 데 유용할 수 있습니다.

하지만 만약 Orbit의 유지보수가 중단되거나 더 이상 지원되지 않는 상황이 발생한다면, 프로젝트가 해당 라이브러리에 깊게 의존하고 있을수록 이를 제거하는 데 많은 비용과 시간이 들 수 있습니다. 특히 서비스 규모가 커질수록 이러한 의존성은 아키텍처의 유연성을 저해할 수 있습니다.

> Orbit의 단점이 아닌 서드파티 라이브러리의 단점이라고 보실 수 있지만, Orbit은 프로젝트의 기반이 되는 아키텍쳐 패턴과 깊게 연관이 있어 위험성이 증폭됩니다.

### 2. Orbit을 사용한 ViewModel 테스트?

기존 홍익열공이 앱에서는 도메인 로직에 대한 단위 테스트를 작성해왔습니다.
이를 확장하여 ViewModel 단위테스트를 작성하기로 결정하였고, 신규 피쳐에 대해선 `TDD`로 ViewModel을 구현하는 것을 목표로 하고있습니다.

하지만 Orbit의 경우 `Turbin`(Flow 테스트 라이브러리)을 기반으로 테스트를 지원하지만, 기존의 Orbit을 사용하지 않고 테스트를 하는 방법과 코드의 적지않은 차이가 존재합니다.
**이 말은 즉슨, 기존의 `Turbin`을 활용하여 적절히 테스트를 할줄 아는 사람조차 Orbit의 환경에서 테스트를 하려면 또다시 배워야한다는 단점이 있습니다.**

테스트를 팀에 도입할 때 자주 실패하는 이유 중 하나는 테스트 도구에 대한 러닝 커브입니다. 
팀원 중 한 명이라도 해당 도구에 대한 이해도가 낮다면, 실제로는 실패해야 할 테스트가 통과하는 상황이 발생할 수 있습니다.
이러한 테스트는 오히려 오류를 더 찾기 어렵게 만들며, 테스트를 하지 않느니만 못한 상황이 됩니다.

그래서 테스트 도구를 선택할 때는 신중할 수밖에 없고, 팀 내 우려도 생기게 됩니다. 
시간이 지나면 저나 동료 개발자가 해당 도구에 익숙해질 수는 있지만, 새로운 팀원이 합류했을 때 온보딩 비용이 더 커지는 문제도 있습니다.

따라서 저는 테스트 도구는 보편적이고, 단순하며, 직관적인 것을 선택하는 것이 유리하다고 생각합니다. 
**이런 관점에서 Orbit의 특수한 테스트 문법은 팀 생산성과 유지보수 관점에서 오히려 최악의 선택지가 될 수 있다고 판단하였습니다.**


<br>

## 결론

MVI를 잘 모르는 상태에서, 구현에 도움을 주는 도구로는 Orbit은 매우 매력적인 선택지가 됩니다.
또한 매우 아름다운 코드 구조와 컨벤션을 제공하며 생산성에도 도움을 줍니다.

따라서 ViewModel 테스트를 하지 않고 적은 인원으로 빠르게 피쳐를 개발해야 하는 상황에선 추천드립니다.

> 라이브러리 선택에 정답은 없습니다.
각자 또는 팀에게 주어진 상황에 맞추어 합리적인 선택을 하시길 바랍니다.

긴글 읽어주셔서 감사합니다.