

1. **Assessment of the responsiveness of the application in the context of the task/environment.** 
> The response of the application was extremely smooth, but it depended on the device that worked on it 

2. **Overall latency permitted between physical event and output (control output or display of data).** 
> The latency was almost unrecognizable is it was approximately 10-25ms during the servo motor testing

3. **What deadlines need to be met?** 
> we put 4 deadlines:
   * Preparation for the presentation.
   * Check what we achieved.
   * Finished the PCB design along with ordering the component.
   * Review everything and test Qt.

4. **What is the sampling rate?** 
> It found it approximately 1kHz

5. **Buffering of data: how many samples?** 
> We didn't need to do any buffer for the data since that they called from the API

6. **How does the buffering impact on the realtime performance and how much latency is introduced?** 
> Since there was no buffering used, therefore, the latency was hardly recognizable 

7. **Postprocessing of data and how that introduces latencies/processor load?** 

8. **How many channels?** 
> We used ports 

9. **What bus protocol should be used (I2C, SPI, ...) and why?** 

10. ** Low-level implementation: kernel or userspace and why?** 
> We used both Kernel and userspace since we have to type of controlling manual and automatically 

11. **Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.** 
> **Unfortanlty due to the COVID-19 we couldn't finish the hardware and test it with GUI**

12. **How many threads are needed and/or how can the load be distributed to allow a responsive application?** 

13. **How to implement the GUI? Permitted refresh rate and latency resulted from it.** 

14. **Structure of the software in classes, associated unit tests to turn it into reliable software**

15. **Team structure: which roles in a team of 3 and how equal contributions are guaranteed?** 
  * Ahmad Mohammed: was the manager and working on some of the code
  * Mohamed Salih: was responsible for the hardware and some of the code
  * Mohamed Abdallah: was responsible for the electric section
> More can be found here :point_right: [Team](https://github.com/Ahmad138/SatRot/wiki/Team)

16. **How much time is allocated to hard, software and debugging and how is this interleaved?** 
> For the hardware we spend 2 weeks on finish it and resolving every problem with, therefore every time a stage finished it checked if there are any issues and fixed immediately to reduce wasted time, for the software maximum of 2 days were given to solve the bug.

17. **Which version control software is used? How are releases/milestones done and numbered?** 
> Qt 14.5 was used along Qt5, the releases and milestones can be found :point_right: [Project management ](https://github.com/Ahmad138/SatRot/wiki/Project-Management)

18. **What is the release strategy/publication/publicity? How is that measured and deemed to be successful?** 
> The release strategy was forcing on Twitter and Facebook at the beginning and the plan was to make 2 posts per/day to drag audience attention every day and that will make them have more interest on the project

19. **Would users of social media or general users would like it and share it?** 
> yes, because its the human nature to like and share an interesting idea and everything that has a relation to space

20. **Measurement of success of the application in the context of the problem given and evaluation of it.** 

21. **Originality of the project, impact, usefulness and able to demonstrate realtime performance.**