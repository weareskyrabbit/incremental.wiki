```Java
List<String> included = 
new ArrayList<>();
String include(String path) {
  if (!included.contains(path)) {
    included.add(path);
    return Reader.use(path, Reader::read);
  }
  warn(path + " has already been included");
  return "";
}

```