# What are we doing in our project?
In this project, we are creating an android application that helps Wits course coordinators deal with students who want to register for a course in the middle of the year, the application allows the student to send a request to the coordination, the coordinator receives the request, deals with it, and then send back a response to the student.

## How the application works?
The application allows users to create their own personal accounts. If the authenticated user is a student, they'll see an option that allows them to fill in details about them and upload a form, and then send a request to the coordinator of a course they want to register. If the authenticated user is a coordinator, they'll see all students requests sent to them if there are any sent to them. The coordinator would consider the request, decide whether to register the student or not and then send a response with an option of adding a comment to the student.

## An overview of the sections we've completed so far

### Version 1.0
So far we have the login, sign up features. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will able to log in.

After a successful login, students will be taken to a view that allows them to upload a from(concession form) and the coordinator will be taken to a view that'll show them requests from students.  

## 4+1 View model

### Deployment View
<html>
<head>
<title>Deployment</title>
<meta charset="utf-8"/>
</head>
<body><div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile userAgent=\&quot;Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) draw.io/8.8.0 Chrome/61.0.3163.100 Electron/2.0.2 Safari/537.36\&quot; version=\&quot;9.1.2\&quot; editor=\&quot;www.draw.io\&quot; type=\&quot;device\&quot;&gt;&lt;diagram id=\&quot;d1f88401-3d47-2d2b-1ed6-4bb63b56dca3\&quot; name=\&quot;Page-1\&quot;&gt;5Vpbc5s4FP41PDoDEjc/Ok6y7c5k26kftn2UQdjaAGKE7Nj99XswwhgQCbVxd93mISOO7t93rkoMPE92fwiSrZ95SGMDmeHOwA8GQlPbhd+FYF8KXBeXgpVgYSmyasGCfadKaCrphoU0bwyUnMeSZU1hwNOUBrIhI0Lw1+awiMfNXTOyoh3BIiBxV/o3C+VaSS3TrDs+ULZaq619R3UsSfCyEnyTqv0MhKPDT9mdkGotNT5fk5C/nojwo4HngnNZtpLdnMYFtBVs5bynnt7juQVN5aAJ6hxbEm/U3Y05Mmb3Id2ygBbt+3sDuTGsdr8U0FoVraOkEjzzJQPwkPlQzlP9sPGynnO4sNxXIK9lEkPLgj4Ss1UK7QCOTQUI1lyw7zyVpBqxpUIyIGimRkqegTRicTznMReHFXHoUD+0QZ5LwV/oSY+Plth1j6coVqO7XsysIxOg4JQnVIo9DFETsNJlpdtYQfhaK4pj+qVsfaIj2FYDiVLO1XHlmiBoKI56+LJ6+Hrc0WAjGU+h8zHdMsHTpLjPUAJnaSg47ILMT4uL2fsfkWWjO6dBl+t06LJ9p0sX8sagC3XpaiP/xARdkrwwngUVcNk32OpIrktR5Ac0CHQULX3HBp83CkUe8t81KIy6DLnWGAzhsQzqRsGvQnVlHjpvZnfBd0YxD1tjHi0caRrOiogOXylPaREbamThkmL/FT4m5p1pokryDSTmHfKcQrBj8ms1HNpln1MN/UwFg3MXtDzUkNKwkx+0AIUz8o0IWnmLJGJFq2FID3wDWQ2wSiZoTCTbNo+hA1vt8JkzOGAdpKojHd1ei6/y+GrWaYbQXshtLWS2Firv3FnowP3x2sPUwe+xxTlPMuD+B8LZMwu/USK+0BUD8yHKjmdZdrHjbFtpRF29lYbedGmOZKW4E8YsjaFavkafps4Idjp9304hk82KZnDkCt//Q6XcVwm0XwmOibM9GBz/TXSsDhJIAwQax7AmyGsQ4TUX4FGU00sNAfVl5V8ogSIoKXKFPxef/irybSLJIXsYahkJCyd7MI2JOLGNCY1sEult45eJdF6TOGx2Lch2NaHOmo4Q6lBf4q54DHgcQyVb+KmhTM55GtA8hyn5bXq1qdP0adju5uaW9UaMvIgQTWp+MSEbkdObJcNukGFbmgBzNTL6svCF5KJ4q/nVsm6v+YbgaH2Rp/FFY9Q8yNGE89/P3TiaQvN6Gu71aPgMlDIiwUWp7R3JXm6TE2dQXqurk8bIa1G34PiYZDEtCv28A95JJbqMefByKCGrx2vLLT+fWLHboZTU1almq0Ttr1APXcZZ1Wila41qtCeFPoXZHSdDRmaH1DZZg4vPbt3TXmq88hP3Zd2zjVwD3iyC6DEoIbj9+OQ3i/6pLjxpa6wRXGX11ne+qzwP///EAfpmE2lraFAaoyjBfWnXjz+4VK/Yha3cZiiyTGcAFdonljGoGPAUes0nllIVfp8nFuz+rNDf+/58XnCvvONpcO8j7wrBfYpaRtL+O8DQ0G6Z/jsrnR3Z4bP+C3o5vP4vBfz4Lw==&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div>
<script type="text/javascript" src="https://www.draw.io/js/viewer.min.js"></script>
</body>
</html>


