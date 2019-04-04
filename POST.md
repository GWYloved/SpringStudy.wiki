#Post

```
    /**
     * 普通的post
     * @return
     */
    @RequestMapping(value = "/post/hello", method = RequestMethod.POST)
    public String postHello(){
        return "hello";
    }
```

```
    /**
     * 带参数的post
     * @param name
     * @return
     */
    @RequestMapping(value = "/post/hello", method = RequestMethod.POST)
    public String postHello(@RequestParam String name){
        return "hello"+name;
    }
```


