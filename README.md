# Gangmin Lee의 GitHub Pages

Jekyll과 Minima로 구성한 개인 블로그용 사이트입니다. [게시된 사이트](https://rkdals0301.github.io/)에서 글을 볼 수 있습니다.

## 글과 페이지

- [_posts/](_posts/)에는 블로그 글을 넣습니다. 파일명 형식은 `YYYY-MM-DD-제목.markdown`입니다.
- [index.markdown](index.markdown)은 홈, [about.markdown](about.markdown)은 소개 페이지입니다.
- [_config.yml](_config.yml)은 사이트 설정, [Gemfile](Gemfile)은 Ruby 의존성을 관리합니다.

## 로컬 미리보기

Ruby와 Bundler를 설치한 뒤 저장소 루트에서 실행합니다.

```sh
bundle install
bundle exec jekyll serve
```

[http://localhost:4000](http://localhost:4000)에서 미리 볼 수 있습니다. 배포용 빌드는 `bundle exec jekyll build`로 생성하며, 결과는 `_site/`에 저장됩니다.
