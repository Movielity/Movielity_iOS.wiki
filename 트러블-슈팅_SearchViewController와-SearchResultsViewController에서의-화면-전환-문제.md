## 문제 상황
지금 코드에서는 `UISearchController`가 **SearchViewController**와 **SearchResultsViewController** 두 군데에서 사용되고 있는데. 문제는 두 컨트롤러가 각각 **다른 API**를 연결하고, 검색어가 입력될 때 **적절한 화면 전환과 데이터 흐름**을 보장해야 한다는 점이 고민이었습니다.

하나의 검색어가 입력되면 **API 호출을 통해 실시간으로 결과를 갱신**해야 하는데, 이를 **RxSwift**로 깔끔하게 처리하면서도 **불필요한 호출을 제어**하는 게 중요한 지점이라는 생각이 들었고,또 검색어가 없을 때는 **SearchViewController로 자연스럽게 돌아와야** 하는데, 화면 전환 시점과 데이터 처리 흐름에서 꼬이지 않도록 구현하고자 했습니다.

## 해결 방안
이 문제는 UISearchResultsUpdating 프로토콜을 활용하여 매끄러운 오버레이 전환을 구현하였습니다. 사용자가 검색바에 입력을 시작하면 해당 프로토콜이 즉시 트리거되며, searchResultsController가 기존 화면 위에 부드럽게 오버레이로 전환됩니다. 이를 통해 검색 결과를 실시간으로 반영하면서 자연스러운 화면 전환을 제공하였습니다.

``` swift
// 검색 결과 업데이트
extension SearchViewController: UISearchResultsUpdating {
    func updateSearchResults(for searchController: UISearchController) {
        guard let inputSearchText = searchController.searchBar.text else { return }
        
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
