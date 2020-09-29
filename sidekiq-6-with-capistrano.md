Checkout this [issue](https://github.com/seuros/capistrano-sidekiq/issues/224) for further information.

Please run this on server:\
`loginctl enable-linger USERACCOUNT`\
Please run this in local:\
`bundle exec cap [ENV] sidekiq:install`\
Edit sidekiq restart shell script:\
path `/home/apps/.config/systemd/user/sidekiq.service`\

Start new service with:\
`systemctl --user enable sidekiq-production`\
`systemctl --user start sidekiq-production`\
Check service status:\
`systemctl --user status sidekiq-production`
