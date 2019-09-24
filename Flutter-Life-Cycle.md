# StatelessWidget / StatefulWidget
* Flutter의 모든 UI 요소들은 Widget 이다.
* StatelessWidget : Immutable State / StatefulWidget : Mutable State
<img width="679" alt="스크린샷 2019-09-24 오후 2 22 34" src="https://user-images.githubusercontent.com/35360696/65483771-63317a80-ded8-11e9-826a-41fab6c1b73f.png">

>  Stateful에선 state object를 통해 build를 하게 된다.

* https://medium.com/flutter-korea/flutter-state-management-%EC%8B%9C%EC%9E%91-a5408f7a86dd

***

# LifeCycle 

## 1. 전체적인 과정

<img width="687" alt="스크린샷 2019-09-24 오후 2 40 12" src="https://user-images.githubusercontent.com/35360696/65484144-7133cb00-ded9-11e9-8e81-0f4dc0f7e6a9.png">
<img width="671" alt="스크린샷 2019-09-24 오후 2 41 40" src="https://user-images.githubusercontent.com/35360696/65484149-742ebb80-ded9-11e9-8bdd-b04c736263c6.png">

1. Stateful의 Constuctor가 제일 먼저 호출이 됩니다.
1. 그다음 createState() : State를 생성
1. initState() : State 초기화
1. build() : Redering
1. Stateful build()가 실행될때 Stateless 의 Constructor가 실행이 됩니다.
1. 이어서 Stateless의 build()가 실행되어 화면에 무언가를 출력하게 됩니다.
1. 이 후 사용자의 입력 및 이벤트가 발생하면, Stateful의 setState()가 호출로 State의 변화가 발생합니다.
1. 그다음 4.5,6의 과정이 재 실행됩니다.
1. 이때 Widget의 변경이 발생(소스변경같은 상황), 그래서 Stateful 의 didUpdateWidget()이 호출되고
1. Statefule의 build()가 실행되고 다시 4,5,6번이 실행이 됩니다.


* http://blog.naver.com/PostView.nhn?blogId=deepplin&logNo=221439113975&parentCategoryNo=&categoryNo=270&viewDate=&isShowPopularPosts=true&from=search

## 2. StateFul Widget LifeCyce 
```
> 다음과 같은 단계를 포함하고 있다.
* createState()
* mounted == true
* initState()
* didChangeDependencies()
* build()
* didUpdateWidget()
* setState()
* deactivate()
* dispose()
* mounted == false
```

### 1.  createState()
StatefulWidget을 빌드하도록 지시하면 즉시 `[createState()]`가 호출된다. 이 메서드는 반드시 존재해야 한다.
```
class MyHomePage extends StatefulWidget {
  @override
  _MyHomePageState createState() => new _MyHomePageState();
}
```
### 2. mounted is true
`createState`가 state클래스를 생성하면 `buildContext`는 state에 할당 된다.
(`BuildContext` 는 위젯이 배치된 위젯 트리의 위치를 단순화 한 것이다.)
모든 위젯은 `bool`형식의 `this.mounted` 속성을 가지고 있다. buildContext가 할당되면 `true`를 리턴한다. 
위젯이 `unmounted` 상태 일 경우, `setState`를 호출하면 `error`가 발생한다.


* https://flutterbyexample.com/stateful-widget-lifecycle/#6-didupdatewidget
* https://jaceshim.github.io/2019/01/28/flutter-study-stateful-widget-lifecycle/
* https://javaexpert.tistory.com/974

***
