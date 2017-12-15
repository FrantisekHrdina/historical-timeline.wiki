<h2>3rd Milestone Project Requirements</h2>
    <p><strong>project done:</strong> <strong><span style="color:#FF0000;">Mon 18.12.2017 23:59</span></strong><br /><strong>evaluation submitted:</strong> <strong><span style="color:#FF0000;">Fri 22.12.2017 23:59</span></strong></p>
    <h3>Project Requirements:</h3>
    <ul>
      <li>User interface <ul>
          <li>
            <div>To start the web application you have to configure maven plugin (tomcat7 or jetty). It is very important that it’s super easy to start the web application from command line. So for example using tomcat7 plugin, the following sequence of commands should start the web application: “mvn clean install &amp;&amp; cd web &amp;&amp; mvn tomcat7:run”</div> </li>
          <li>
            <div>The web application must be available on the following HTTP context http://localhost:8080/pa165</div> </li>
          <li>
            <div>Your application should use in-memory database. This means that after application restart (killing web container and starting it again with mvn tomcat7:run) the data may be reset.</div> </li>
          <li>
            <div>Implement the user interface using Spring MVC or Angular JS. </div> </li>
          <li>
            <div>The user interface should allow to carry out all business functions of your system.</div> </li>
          <li>
            <div>You should fill in all the necessary data automatically. So for example you can use Web Listener to load data during Web Application startup.</div> </li>
          <li>
            <div>Make sure there are validations implemented on user interface.</div> </li>
          <li>
            <div>Your user interface should use either Facade layer or REST layer to access the system. Do not directly access database and do not directly use Service layer.</div> </li>
          <li>
            <div>The web interface layer may reside in separate maven module (if this is helpful).</div> </li>
          <li>
            <div>Each member of the team must implement (mostly independently) part of user interface. Including controller and view.</div> </li> </ul> </li>
      <li>REST layer: <ul>
          <li>
            <div>Your application should have a basic REST interface.</div> </li>
          <li>
            <div>At least one entity and operations on that entity must be exposed.</div> </li>
          <li>
            <div>This is mainly to demonstrate you can implement this, it’s not necessary to have all application functions accessible through this interface.</div> </li>
          <li>
            <div>The REST must be accessible at http://localhost:8080/pa165/rest</div> </li>
          <li>
            <div>it is not required to have the interface secured.</div> </li>
          <li>
            <div>You should include a README file with instructions how to test the REST interface (e.g. CURL commands for command line).</div> </li> </ul> </li>
      <li>Security: <ul>
          <li>
            <div>There should be at least 2 roles in the system (e.g. Administrator, User). Each role should have some differences in user interface or in capabilities.</div> </li>
          <li>
            <div>There should be login form (not HTTP Basic)</div> </li>
          <li>
            <div>Registration is NOT required. You can prefill the users and their passwords in the database.</div> </li>
          <li>
            <div>Password should not be saved in the database in open form.</div> </li> </ul> </li> </ul>
    <h3>Evaluation Checklist:</h3>
    <ul>
      <li>The maximum number of points that you can assign for this milestone are 10 points;</li>
      <li>Make sure to test the application mainly from the user perspective. Your evaluation report should list bugs in the system. This buglist will be used during final defense to make sure they are not present anymore;</li>
      <li>-1 points if it is not possible to compile the project and run tests using “mvn clean install”;</li>
      <li>-1 points if there are test failures;</li>
      <li>minimally -1 point for each of the unmet project requirements;</li>
      <li>-1 point for each occurrence of a team member not contributing enough;</li>
      <li>If a team member was not contributing at all, or very little, you should explicitly say this in your evaluation report. Tutor will follow up on this information;</li> </ul>