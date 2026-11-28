# Use this Dockerfile to create minimal reproductions of issues

FROM ruby:3.4@sha256:4a8ce6f3fffaabf9ef030f091c8e9d0560b6381aa64949a043c83dc123a08433

# throw errors if Gemfile has been modified since Gemfile.lock
RUN bundle config --global frozen 1

WORKDIR /usr/src/app

COPY . .

RUN bundle install
RUN bundle exec rake compile

EXPOSE 9292
CMD bundle exec bin/puma test/rackup/hello.ru
