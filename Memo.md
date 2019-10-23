```Java
class Driver {
    private static void usage() {
        System.out.println("usage:free <path> [-debug]");
    }
    public static void main(String[] args) {
        if (args.length == 0) { usage(); }
        String input 
        Vector<Token> tokens = tokenize(args[0]);
        tokens = pre_process(tokens);
    }
}
class Tokenizer {
    Vector<Token> tokenize() {
        
    }
}
class PreProcessor {
    List<String> included = new ArrayList<>();
    String include(String path) {
        if (!included.contains(path)) {
            included.add(path);
            return Reader.use(path, Reader::read);
        }
        warn(path + " has already been included");
        return "";
    }
}
class Token {
    String path;
    int line;
    int offset;
    int type;
    public static final int
        NUMBER     = 256,
        IDENTIFIER = 257,
        PRINT      = 258;
}
class Environment {
    Environment enclosure;
    Vector<Token> tokens;
    
}
```
### CompilingException.java
```java
class CompilingException extends Exception {
    private String path;
    private int line;
    private int offset;
    public CompilingException(String path, int line, int offset) {
        this.path = path;
        this.line = line;
        this.offset = offset;
    }
    public warning(String message) {
        System.out.println("Warning:" + message);
        // recover();
    }
    public error(String message) {
        System.out.println("Error:" + message);
        exit(1);
    }
    public void parsing_error(String message) {
        StringBuilder builder = new StringBuilder();
        builder.append(String.format("%s:%d:%s¥n", path, line, message));
        for (int i = 0; i < offset; i++) {
            builder.append(' ');
        }
        builder.append('^');
        error(builder.toString());
    }
}
```
## example
```
Error:main.c:5:expected NUMBER, but found STRING
n = 1 + "2" * 3;
        ^
```