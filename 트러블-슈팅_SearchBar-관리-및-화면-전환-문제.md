## **문제 상황과 고민**

지금 코드에서는 `UISearchController`가 **SearchViewController**와 **SearchResultsViewController** 두 군데에서 사용되고 있는데. 문제는 두 컨트롤러가 각각 **다른 API**를 연결하고, 검색어가 입력될 때 **적절한 화면 전환과 데이터 흐름**을 보장해야 한다는 점이 고민이었습니다.

하나의 검색어가 입력되면 **API 호출을 통해 실시간으로 결과를 갱신**해야 하는데, 이를 **RxSwift**로 깔끔하게 처리하면서도 **불필요한 호출을 제어**하는 게 중요한 지점이라는 생각이 들었고,  또 검색어가 없을 때는 **SearchViewController로 자연스럽게 돌아와야** 하는데, 이 전환 로직도 최대한 매끄럽게 처리하고자 했습니다.

이 모든 흐름을 안정적으로 구현하려면, **검색어 입력과 결과 표시를 두 컨트롤러 간에 일관성 있게 유지**해하여  화면 전환 시점과 데이터 처리 흐름에서 꼬이지 않도록 구현하고자 했습니다.

## 고민한 문제 해결 방안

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

`SearchViewController`가 **`UISearchResultsUpdating` 프로토콜**을 통해 검색어 업데이트를 감지하고, 입력된 검색어를 **Observable로 변환**해 `ViewModel`로 전달해요. API 호출 후 **검색 결과를 SearchResultsViewController에 바인딩**하고, 결과가 업데이트될 때마다 **CollectionView를 갱신**하게 했습니다.
