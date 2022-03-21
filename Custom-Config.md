We use [Konf](https://github.com/uchuhimo/konf) for config parsing. To have your own ConfigSpec be added to the list to be parsed, in your Guice module you would do something like:
```
    @ProvidesIntoSet
    fun getSpec(): ConfigSpec {
        return BaseSpec
    }
```

We will auto find it, and then you can `@Inject` the Config object into your code and read your specs!