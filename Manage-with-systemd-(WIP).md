This is a placeholder page to add some (recommended?) practices on running eye in a server using systemd.


Files:

    # /etc/eye/config.rb
    # vi:syntax=ruby   

    Eye.load('./apps-enabled/*.rb')

    Eye.config do
      logger '/tmp/eye.log'
    end

and

    # /etc/eye/apps-available/my_app.rb
    # a normal eye file, but don't set things in the global scope,
    # everything inside the `Eye.application 'myapp'` block

    Eye.application 'myapp' do
      cwd = "some/dir"
      env "RAILS_ENV" => rails_env
      process "thin" do
        # Note: use binstubs to ensure the right ruby version etc is used"
        start_command "bin/thin start ..." 
      end
    end
    


and

    # /lib/systemd/system/eye.service
    # vi:syntax=dosini

    [Unit]
    Description=Run the eye daemon

    [Service]
    Type=forking
    PIDFile=/var/run/eye.pid
    ExecStart=/usr/local/bin/eye load /etc/eye/config.rb

    
Then hopefully with `systemctl start eye.service` everything will work...
    