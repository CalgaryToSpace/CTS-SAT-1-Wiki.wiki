Final AIT (Assembly, Integration & Testing) refers to the stage of the satellite in which all the flight hardware is assembled, integrated together, and tested.

This is the final test of all the systems in terms of design & concept, and is the last stage for troubleshooting before everything is epoxied, vibration tested, and ultimately integrated into the rocket to be launched into orbit. This presents unique opportunities for last-minute troubleshooting. In our specific case, we noticed a few things pop up in the process:

* We had an antenna deployment cable get pinched between the frame wall & the rest of the frame/ADCS. This led to that channel immediately powering off as a preventative measure & an overcurrent fault. What this meant was that a wire was shorting either the ground or the frame.
  * We solved this by rerouting the cable such that it didn't come in contact with the frame.

* After the LEOPS (what does this stand for?) procedure, the antenna wouldn't deploy. This was traced back to a capacitor shorting with the frame's endplate. Had this been tested without being connected to the frame, it wouldn't have been detected - there was nothing within the documentation suggesting that this would've occurred. This underlines the importance of:
  * Realizing that documentation and reality are different. In our case, it was the orientation of the connector and the capacitor on the antenna that were different, meaning our models were incorrect.
  *  You need to inspect and document these differences between the models & reality throughout an AIT campaign. This is done preferably by:
     * Measuring with detailed photos taken that have a ruler in frame - do this immediately when they are first received and have that saved in a folder on the shared GDrive that people know about. Then compare it to the CAD models by at least 2 people, and correct from there
  * That you need to be methodical and comprehensive in testing - that it was wise to test everything in the frame as if it'd be in orbit and on an individual-component-level, that you need to check if the components respond as expected before & after a test, and that this needs to be done slowly, with rest breaks in between tests.

* The Deployable Composite Lattice Boom needed its deployment mechanism troubleshooted due to concerns about its length and boom design mount being changed. The DCLB's length was changed by its researcher, and the deployment mechanism was changed after our failure at the vibration testing campaign we were part of at the ESA. These changes were designed to make it harder for the boom to release, which would've let us more easily reach our vibration goals then, but lead to the longer-length boom not being deployable. 

  * We resolved this by adding a nitinol leaf spring and taking careful measurements on how far we stowed the boom into the mechanism. If this were to fail in-orbit, we've also done some calculations on what spinning the satellite to deploy it might look like.

