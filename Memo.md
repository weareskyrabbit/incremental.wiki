```Java
class Driver {
    private static void usage() {
        System.out.println("usage:free <path> [-debug]");
    }
    public static void main(String[] args) {
        if (args.length == 0) { usage(); }
        Vector<Token> tokens = tokenize(args[0]);
        tokens = pre_process(tokens);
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
```