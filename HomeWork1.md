# Objective
Create a new Docker Image based on the base course Image, use that to create a R notebook with the specified requirements.

# Duration
Estimated Time: 1 hour
Actual Time: 2.5 hour

# Procedures
### Creating the Image and the Notebook
Wrote a DockerFile which specified that it should inherit from the base course image.\
DockerFile also contained instructions to install the two packages.\
Built the Image with the ```build``` command using the command line.\
Ran a container of the image and opened up Rstudio in the browser.\
Created the Rnotebook using the instructions provided.


# Conclusion
The homework allowed me to learn a lot about using Docker. I am now much comfortable with the technology.

# Key Notes
DockerFiles as just text files and are much like bash scripts. \
Always use SSH to clone a GitHub repository since there will be problems with pushing if you clone using HTTPS.