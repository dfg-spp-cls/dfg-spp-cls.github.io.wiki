# Prerequisites:

- install [Ruby](https://www.ruby-lang.org/en/documentation/installation/)
    - [RubyInstaller for Windows] (https://rubyinstaller.org/)

- install [Jekyll](https://jekyllrb.com/docs/installation/)
    - [Jekyll on Windows](https://jekyllrb.com/docs/installation/windows/)

- install [Bundler](https://bundler.io/)
   - `gem install jekyll bundler`

# Testing:

* `bundle exec jekyll serve --trace`
* http://localhost:4000

# Update:

* ` bundle update`
* `gem update`

# TroubleShooting

* `bundle config build.nokogiri --use-system-libraries`
* `gem install nokogiri`