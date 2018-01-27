 knife search 'roles:color-eleven-base' -c ~/.chef/knife-green.rb

knife search 'chef_environment:websaas-stag' -c ~/.chef/knife-prod.rb   -i | sort

knife environment list -c ~/.chef/knife-green.rb