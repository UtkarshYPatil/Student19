# Student 19 - FSD-II Practical Exam

## Program 1 (E05): Servlet Life Cycle and Request Parameter Demonstration

Folder: `Student19_P1`

Create a servlet that demonstrates init(), service() and destroy() through clear log messages. Provide an HTML form that submits a student's name, roll number and course using GET. Read the submitted values with getParameter() and display them in an HTML response. Explain when the container invokes each life-cycle method and how request parameters are received.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H10): Secure a Multi-Page Web Application Using Servlet Filter and Session

Folder: `Student19_P2`

Develop a JSP/Servlet application with login, dashboard, profile and logout pages. Implement authentication with HttpSession and a servlet Filter that protects all restricted URL patterns. The filter must verify both the session and required user attributes, allow valid requests through FilterChain.doFilter(), and redirect unauthenticated users to login. Include a logout servlet that invalidates the session. Test direct URL access, expired/invalid sessions and normal authenticated navigation; explain filter lifecycle and request flow.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).
