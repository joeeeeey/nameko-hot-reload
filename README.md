# nameko-hot-reload

Hot reload for nameko services. Inspired by [nameko_extras](https://github.com/Babylonpartners/nameko-extras)


### Installation

```bash
pip install nameko-hot-reload
```


## Logging config from file

Logging may be configured from a file through the ``--logging-config-file`` option.

```bash
nameko_hot_reload run <module>[:<ServiceClass>] --config ./foobar.yaml --logging-config-file ./logging.conf
```

## Autoreloading

For autoreloading simply add this key to your nameko config file.

```yaml
AUTORELOAD: true
```

And instead of running your service with the `nameko run` command, use `nameko_hot_reload run`.

## License

This project is licensed under MITNC-1.0 (MIT + NO CLAUDE). See [LICENSE](LICENSE).
