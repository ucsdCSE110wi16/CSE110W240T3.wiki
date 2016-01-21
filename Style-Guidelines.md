Actual Google's [Android code guidelines](https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md)

Below is just general java code guideline:





This project loosely adheres to [Google Java Style](https://google.github.io/styleguide/javaguide.html).  

### Whitespace
Use **4 spaces for tabs.**
This differs from Google in that they prefer 2 spaces for tabs.

### Variables
Variables should be named in lower camel case:

    int maxCount = 10;
    short minCount = 0;

Prefixes and suffixes such as: `mInstanceVar` and `_memberVar` should **not** be used.
### Functions
Functions are also declared in lower camel case, with arguments in camel case:

    public int fooBar(int argument) {
        return argument;
    }

### Class Declarations
Classes should be named in upper camel case, with K&R braces:

    public class MyJavaClass {
        private int data;
        private MyOtherClass otherClass;

        public int memberFunction(int argument) {
            return 0;
        }
    }

### Commenting
Use common sense when commenting. You should describe how to use a class you define. Function arguments that aren't self explanatory should be commented. 

### Exceptions
Utilize checked exceptions for **commonly expected, manageable errors**. Use unchecked `RuntimeException` or a sublcass of `RuntimeException` for **unexpected, unmanageable errors**.

    public class CloudServiceClient {
        private URL endpoint;
        private String username;
        private Password password;

        public CloudServiceClient(URL endpoint, String username, Password password) {
            if(endpoint == null || username == null || password == null) {
                throw new IllegalArgumentException("Arguments cananot be null");
            }
            this.endpoint = endpoint;
            this.username = username;
            this.password = password;
        }

        public void connect() throws IOException {
            SomeSocket socket = new Socket(endpoint);
            if(!socket.connect()) {
                throw new IOException("Unable to open Socket"); // Throw a Checked IOException
                /*
                  Any function calling connect() must try-catch it, 
                  or mark itself as throws IOException
                 */
            }
            SomeObject object = null;
            object.thisThrowsNPE(); // Null access throws NullPointer Exception
        }
    }

Use Checked Exceptions Sparingly. Checked exceptions can easily proliferate and bubble up code if developers choose to rethrow a checked exception, rather than handle it themselves in a try-catch block.

In a nutshell, use checked exceptions for cases where an error is common or often expected, such as disconnected networks, or raising manageable errors, such as invalid SSL certificates, etc.

Use RuntimeExceptions for developer faults, and unrecoverable errors.

