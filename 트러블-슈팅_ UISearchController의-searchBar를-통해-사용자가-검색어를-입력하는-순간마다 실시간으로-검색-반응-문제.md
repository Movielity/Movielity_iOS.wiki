## 문제상황
UISearchController의 searchBar를 통해 사용자가 검색어를 입력하는 순간마다 실시간으로 반응해야 하는데 여기서 그냥 API를 호출하면 검색이 너무 자주 발생할 수 있는 문제가 발생하였습니다.

## 해결방안
RxSwift를 활용해 검색어를 Observable로 변환하고, **debounce와 distinctUntilChanged**를 사용했습니다. 이렇게 하면 사용자가 입력을 멈추고 잠깐 기다린 후에만 API가 호출되니까, 불필요한 API 호출을 최소화하는 것으로 진행하였습니다.



**2. 검색 결과 표시**
### **RxSwift의 Driver로 검색어와 결과를 연동**

검색어 입력 시 불필요한 API 호출을 막으려면, `debounce`와 `distinctUntilChanged`를 활용해 검색이 빠르게 반복될 때 쿼리가 너무 자주 발생하지 않도록 했습니다.

또, **Driver를 활용하면 UI 관련 업데이트가 Main Thread에서 자동으로 처리**되니까 화면 전환과 데이터 처리를 더 안전하게 관리할 수 있을 거라 판단했습니다.

에러가 발생할 가능성도 고민했는데. 그래서 API 호출 중 오류가 발생하면 빈 배열을 반환(`catchAndReturn([])`)**해서 앱이 죽지 않도록 처리했습니다.

```swift
extension SearchViewController: UISearchResultsUpdating {
    func updateSearchResults(for searchController: UISearchController) {
        guard let inputSearchText = searchController.searchBar.text, !inputSearchText.isEmpty else {
            return
        }

        let searchInput = Observable.just(inputSearchText)
        let input = SearchResultsViewModel.Input(fetchMoviesTrigger: searchInput)
        let output = searchResultViewModel.transform(input: input)

        output.searchMovies
            .drive(with: self) { owner, movies in
                owner.searchResults = movies
                let resultsVC = owner.searchController.searchResultsController as? SearchResultsViewController
                resultsVC?.movie = movies
                resultsVC?.rootView.searchResultsCollectionView.reloadData()
            }
            .disposed(by: disposeBag)
    }
}

```

SearchViewController가 UISearchResultsUpdating 프로토콜을 통해 검색어 업데이트를 감지하고, 입력된 검색어를 Observable로 변환해 ViewModel로 전달해요. API 호출 후 검색 결과를 SearchResultsViewController에 바인딩하고, 결과가 업데이트될 때마다 CollectionView를 갱신하게 했습니다.

```
import Foundation

import RxSwift
import RxCocoa

class TrendingViewModel: ViewModelType {
    
    struct Input {
        let fetchMoviesTrigger: Observable<Void>
    }
    
    struct Output {
        let trendingMovies: Driver<[TrendingMovieResponse]>
    }
    
    private let disposeBag = DisposeBag()
    
    func transform(input: Input) -> Output {
        let trendingMovies = input.fetchMoviesTrigger
            .flatMapLatest { _ -> Observable<[TrendingMovieResponse]> in
                TrendingNetworkManager.shared.trendingMovies()
                    .map { $0.results }
                    .catchAndReturn([])
            }
            .asDriver(onErrorJustReturn: [])
        
        return Output(trendingMovies: trendingMovies)
    }
}


```

