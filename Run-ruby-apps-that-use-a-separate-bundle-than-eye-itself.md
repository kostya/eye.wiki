```
  Eye.application :myapp do
    working_dir '/my/app/root'
    if File.exist? File.join(working_dir, 'Gemfile')
      clear_bundler_env
      env 'BUNDLE_GEMFILE' => File.join(working_dir, 'Gemfile')
    end

    ...
  end
```