# Use this Dockerfile to create minimal reproductions of issues

FROM ruby:4.1@sha256:1708bf09b91141da03e853d11e20610753a2f9619c7fe2664b7b15c9b69ac3e2

# throw errors if Gemfile has been modified since Gemfile.lock
RUN bundle config --global frozen 1

WORKDIR /usr/src/app

COPY . .

RUN bundle install
RUN bundle exec rake compile

EXPOSE 9292
CMD bundle exec bin/puma test/rackup/hello.ru
