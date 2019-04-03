# 环境
Intellij + springboot

# get

```
    /**
     * 无参数的get
     * @return
     */
    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public String hello(){
        return "hello world!";
    }
```

```
    /**
     * 带参数的get方式
     * @param name
     * @return
     */
    @RequestMapping(value = "/hello/{name}", method = RequestMethod.GET)
    public String hello(@PathVariable String name){
        return "hello "+ (name.length() == 0 ? "anouymous":name);
    }

    @RequestMapping(value = "/hello/age={age}",method = RequestMethod.GET)
    public String hello(@PathVariable int age){
        return "hello" + age;
    }
```

```
    /**
     * query式get
     * @param name
     * @param age
     * @return
     */
    @RequestMapping(value = "/hello",method = RequestMethod.GET)
    public String hello(@RequestParam String name,@RequestParam int age){
        return "hello "+ name + "//"+age;
    }
```

```
    //返回json
    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public HelloJson hello(){
        return new HelloJson("world");
    }


    public class HelloJson{
        String name;

        public HelloJson(String name) {
            this.name = name;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }
    }
```

```
    /**
     * 返回文件
     * @param file
     * @return
     */
    @RequestMapping(value = "/file", method = RequestMethod.GET)
    public ResponseEntity<FileSystemResource> file() {
        return export(new File("D:\\jubang.sql"));
    }

    public ResponseEntity<FileSystemResource> export(File file) {
        if (file == null) {
            return null;
        }
        HttpHeaders headers = new HttpHeaders();
        headers.add("Cache-Control", "no-cache, no-store, must-revalidate");
        headers.add("Content-Disposition", "attachment; filename=" + System.currentTimeMillis() + ".mp4");
        headers.add("Pragma", "no-cache");
        headers.add("Expires", "0");
        headers.add("Last-Modified", new Date().toString());
        headers.add("ETag", String.valueOf(System.currentTimeMillis()));

        return ResponseEntity
                .ok()
                .headers(headers)
                .contentLength(file.length())
                .contentType(MediaType.parseMediaType("application/octet-stream"))
                .body(new FileSystemResource(file));
    }
```