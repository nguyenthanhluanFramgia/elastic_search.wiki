
# Steps to run.
1. bundle
2. rake db:migrate
3. rake db:seed
4. rake environment elasticsearch:import:all
5. rails c
  * User.search("user*2").records.to_a

## Implement
1. Install elastic-server
  * https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-14-04
2. Implement in rails
  * https://techmaster.vn/posts/33345/lap-trinh-ung-dung-ruby-on-rails