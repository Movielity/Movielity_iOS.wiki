## 문제상황
Observable.combineLatest를 사용하여 영화와 시리즈 데이터를 결합한 후, 홈 화면에 랜덤으로 포스터 이미지(main Poster)를 선택하는 과정에서, 선택된 포스터가 정확하게 해당 영화나 시리즈에 매핑되지 않는 문제가 발생했습니다.
<br/> <br/>
두 데이터를 결합 하면서 특정 영화나 시리즈의 poster_path가 혼동되어 다른 콘텐츠로 매핑되는 상황이 발생할 수 있는 문제가 있었습니다.
```swift
// 영화와 TV시리즈 데이터를 결합하고, 랜덤 포스터 이미지를 선택
        Observable.combineLatest(trendingMovies, trendingSeries)
            .map { movies, series in
                let moviePosters = movies.compactMap { $0.poster_path }
                let seriesPosters = series.compactMap { $0.poster_path }
                let allPosters = moviePosters + seriesPosters
                let randomPoster = allPosters.randomElement()
                
                if let randomPoster {
                    self.selectedContent.onNext(randomPoster)
                }
                return randomPoster
            }
            .bind(to: randomPosterImageURL)
            .disposed(by: disposeBag)
```
## 해결방안
### first(were: ) 메서드 사용하여 문제 해결


Observable.combineLatest 를 통해 결합한 데이터 즉, randomPoster의 올바른 콘텐츠(영화 또는 시리즈)를 찾기 위해 first(were: ) 메서드를 사용하여 각 영화 또는 시리즈의 poster_path 와 선택된 포스터를 비교하는 로직을 추가 했습니다.
<br/><br/>
first(were: ) 메서드를 사용하면 조건에 맞는 첫 번째 요소를 반환하며, 조건이 없을 경우 nil을 반환하기 때문에 포스터와 해당 영화 또는 시리즈가 정확하게 매칭 되도록 구현 했습니다.


```swift
Observable.combineLatest(trendingMovies, trendingSeries)
               .map { movies, series in
                   let moviePosters = movies.compactMap { $0.poster_path }
                   let seriesPosters = series.compactMap { $0.poster_path }
                   let allPosters = moviePosters + seriesPosters
                   let randomPoster = allPosters.randomElement()

                   if let randomPoster {
                       if let movie = movies.first(where: { $0.poster_path == randomPoster }) {
                           // 선택된 영화 저장
                           self.selectedContent.onNext(movie)

                           if let id = movie.genre_ids {
                               self.fetchGenre(forMovieId: id)
                           }
                       } else if let series = series.first(where: { $0.poster_path == randomPoster }) {
                           // 선택된 시리즈 저장
                           self.selectedContent.onNext(series)

                           if let id = series.genre_ids {
                               self.fetchGenre(forSeriesId: id)
                           }
                       }
                   }
                   return randomPoster
               }
               .bind(to: randomPosterImageURL)
               .disposed(by: disposeBag)

```
first(where:) 메서드를 사용함으로써, 조건에 맞는 요소를 찾기 위해 리스트를 순회하는 횟수를 줄일 수 있습니다.
<br/>
 특히, 포스터가 많을 경우 성능에 긍정적인 영향을 미칠 수 있습니다.