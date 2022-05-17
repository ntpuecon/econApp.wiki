```
library(econApp)
help(Page)
```

```
homepage = Page("首頁")
homepage$create()
homepage$footer$button[[1]]$on()
homepage$add_content("首頁內容")
homepage$tag() |> econWeb::browseTag2()
```

will create 

<img width="356" alt="image" src="https://user-images.githubusercontent.com/6549594/168804982-22b77547-112d-45cc-9086-4152996c9cba.png">

Other pages can be created via:
```
thingPage = Page("找事/物")
pplPage = Page("找人"）
```