```
  Eye.application :myapp do
    working_dir('/my/app/root')
    clean_bundle_env = {}
    if File.exist?(File.join(working_dir, 'Gemfile'))
      clean_bundle_env = `env -i BUNDLE_GEMFILE=#{File.join(working_dir, 'Gemfile')} bash -l -c "bundle exec env"`.lines.inject({}) do |env_hash,l|
        kv = l.chomp.split('=',2)
        env_hash[kv[0]] = kv[1]
        env_hash
      end
    end
    env(clean_bundle_env)

    ...
  end
```