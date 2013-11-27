Welcome to Arquillian Hackergarten!

Are you ready to learn Java EE 7 and give back ? One of the easiest way is to create unit tests. And now you've the opportunity to help!

There is no better way to understand a technology than looking at simple _Hello World_ samples. [Java EE 7 Samples](http://github.com/arun-gupta/javaee7-samples) provide a comprehensive resource to new and updated technologies in Java EE 7. Most of them have ``index.jsp`` that invoke ``TestServlet``. The actual usage of technology is in the ``processRequest`` method which is called from the ``doGet`` method.

The goal of this hackergarten is to convert each usage into one or more unit tests. Of course, you can add more tests too :)

Instructions to run the sample on WildFly 8 and GlassFish 4 are [explained here](https://github.com/arun-gupta/javaee7-samples/blob/master/README.md). Send a pull request after unit tests are ready.

## Expected Goals
1. Create unit tests by converting ``TestServlet`` to JUnit tests. For the converted unit tests, delete ``index.jsp``, ``TestServlet``, and other related artifacts.
2. Add new unit tests not covered by existing ``TestServlet``.
3. Test them by running on WildFly beta2 snapshot and GlassFish 4. CI jobs for ([WildFly](https://arungupta.ci.cloudbees.com/job/Java%20EE%207%20Samples%20on%20WildFly-cb/)) and ([GlassFish](https://arungupta.ci.cloudbees.com/job/Java%20EE%207%20Samples%20on%20GlassFish-cb/)) polls the workspace every 15 minutes.
4. File bugs in [samples](https://github.com/arun-gupta/javaee7-samples/issues/new) (and even fix them ;-) or in [WildFly](https://issues.jboss.org/browse/WFLY) and ([GlassFish](https://java.net/jira/browse/GLASSFISH)).

### Additional Goals
4. Fix any of the [open issues](https://github.com/arun-gupta/javaee7-samples/issues?state=open).
5. Improve/Add documentation.

## Modus Operandi

1. [Issues](https://github.com/arun-gupta/javaee7-samples/issues?labels=hackergarten&page=1&state=open) have been filed to convert/create unit tests for a technology. Assign an issue to yourself, if not already taken, and start working.
2. Create unit tests for one sample and send a pull request.
3. Once the pull request is merged, convert rest of the tests. Feel free to send intermediate pull requests.

We can do more when we work together. Let the hacking begin!