## **고민했던 점**

화면 전환 시 전달받은 데이터(A)와 해당 데이터의 `id`를 사용하여 API 요청을 보내, 두 가지 정보를 추가로 조회합니다: 하나는 `Cast` 데이터(B)이고, 다른 하나는 `Similar` 데이터(C)입니다. 이 세 가지 데이터를 하나의 View에 표시해야 하는 상황입니다. 여기서 문제는, 전달받은 데이터(A)는 `init` 시점에 받아오고, API를 통해 조회한 데이터(B, C)는 비동기적으로 받아오기 때문에, 이 데이터를 적절히 처리하고 바인딩하기 위해 input-output 패턴을 어떻게 적용할지 고민하고 있습니다. 

## **고민 끝에...**

- **데이터 입력과 처리**
초기화시점에 필요한 정보만 받아오기에 별도의 input 구조체를 없앴습니다. 그래서 `movieModel`의 `init` 단계에서 미디어에 대한 데이터 바로 받아옵니다. 전달받은 초기 데이터는 내부에서 바로 처리되며, Observable 형태로 변환되어 뷰와 바인딩됩니다.

```swift
private let movieModel: IntoDetailMovieModel

struct Output {

	...생략
				
        let title: Observable<String>
        let vote: Observable<String>
        let overview: Observable<String>
        let showSaveAlert: Observable<String>
}

init(movieModel: IntoDetailMovieModel) {
        self.movieModel = movieModel
}

func transform() -> Output {

	...생략
				
	let title = Observable.just(movieModel.title ?? "")
        let vote = Observable.just("평점: \(movieModel.vote_average ?? 0.0)")
        let overview = Observable.just(movieModel.overview ?? "")
}
```

- **비동기 데이터 처리**
초기 데이터로부터 `id`를 사용하여 필요한 추가 데이터를 API 호출을 통해 비동기적으로 조회합니다. 이 조회 과정도 별도의 `input` 구조체 없이 네트워크 매니저에서 직접 수행되며, 결과는 Observable로 처리됩니다. `CreditsNetworkManager`와 `SimilarNetworkManager`를 사용해 캐스트와 유사 이미지 데이터를 받아오는 과정을 각각 별도로 처리하여 output으로 제공합니다.
- **Output 중심 패턴**:
이제 ViewModel은 단순히 `transform()` 메서드를 통해 다양한 Observable 형태의 output을 제공합니다. 각 output들은 초기 데이터와 비동기적으로 조회된 데이터로 구성되며, 뷰에서 이를 구독하고 있다가 자동으로 업데이트됩니다.

이러한 방식으로, 불필요한 `input` 구조 없이도 필요한 모든 데이터를 뷰에 전달하도록 구현하였습니다.