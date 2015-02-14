#Introduction
We have applied for GSoC 15 and this is the list of projects we are proposing for the summer. Please note that we have not yet been accepted and we won't know if the project will be part of GSoC until March the second, but this is a list of projects that could be worked on outside GSoC

#Projects list
This is a list of potential projects; some of them might not be totally defined so some work will be expected around definition and fleshing out the ideas exposed in here.

This list will not include smaller fixes or short improvements. As part of your onboarding you will probably start with one of the `bite-sized` issues in our [issues list](https://github.com/mit-cml/appinventor-sources/issues) before choosing a main project for the summer.

## Blocks Editor Projects

### Organising code in the Blocks editor
Currently there is only one main workspace for blocks that they all share. It would be a lot easier to work with bigger projects if there was a way to organise blocks, either by feature, or in folders, or in some other ways.

### Searching blocks in the Blocks editor
When working on bigger projects, it can be rather difficult to find blocks. A way of searching and focusing on certain blocks would be very useful.

### Undo for Blocks editor
Have an `undo` button for the blocks editor. This would be connected to undo in the designer.

## Designer Projects
A number of improvements for the Designer view.

### Multiple file uploads
The current designer only allows uploading one asset at a time. If you need to upload 10 images, you need to do the process 10 times. It would be a much better experience to be able to upload a number of assets in one go.

### Alarms/Warnings for assets (size)
There's a current 5MB limit for apps so uploading assets that add up to close to that limit should generate warnings for the user.

### My projects page (improvements)
#### Organisation (folders)
The `My projects` page could do with a number of improvements, for instance, being able to sort projects within folders.
#### Shortcuts for project actions
It would be very useful to be able to download the sources or the apk directly from the projects page.

### Undo for Designer
Have an `undo` button for the designer. This would be connected to undo in the blocks.

## Component Projects

### Augmented Reality apps with the canvas component
Adding a feed for the camera without using the camera app in the device could provide a way of creating Augmented reality apps.
The following [design](https://github.com/josmas/OurBricks_AppInventor/wiki/Live-Feed-Design) could be a head start for anyone wanting to take on this project.

### Improvements in ListView
Adding different layouts for list views is one of the most asked for improvement from users.

### Menu options
Another highly asked for improvement is to allow to add menu options.

### Add components programmatically
Currently components as `Sprites` have to be added to a `Canvas` to be able to use them. In situations like games, it would be a lot more useful if *Sprites* could be instantiated and created when needed.

## Prototypes and Proofs of concept
This is a list of more research oriented projects. They might not be merged into the main repository straight away, but prototyping projects are very important in Open Source.

### Google cardboard SDK
Research into the [cardboard SDK](https://developers.google.com/cardboard/) for virtual reality and see how it could be integrated into App Inventor.

### Wearables SDK
Research into the [Android Wear](https://developer.android.com/wear/index.html) and see how it could be integrated into App Inventor.

### Internet of things
Some research of the *wide* topic of [Internet of Things](http://en.wikipedia.org/wiki/Internet_of_Things) and see how it could be applied and integrated into App Inventor.

### Apache Cordova Integration
> This is a really ambitious project, not for the faint of heart! 

The integration could be done at different levels, but one that comes to mind right now is to create a parallel class to Form.java based on the Cordova WebViewer, as opposed to extending from Activity as Form does now. The user would have to choose if they want to create a normal App Inventor Screen or a Cordova Screen, and a number of components with their blocks would have to be created on top of the Cordova API.
A big challenge for an intrepid developer (or a team, even!). If you want to discuss it, get in touch.

### Full support for Background processes
This is another BIG and ambitious project; currently App Inventor works on Android [Activities](http://developer.android.com/reference/android/app/Activity.html). There's been some current work to add support for background services (events that can get triggered even when the phone is not active), and that work can be continued during the summer.

### CDK (Component Developer Kit)
This is an idea to allow contributors to create standalone components that can be uploaded dynamically to any server and used in apps. There's some initial work done on this that could be continued during the summer.

### Data sharing
`TinyWebDB` is a good option to send data to the cloud, but it's quite difficult for most of out users to deploy the python script to app engine. There are two types of projects that could be done here, one would be to improve the functionality of *TinyWebDB*, focusing especially on ease of deployment. The other could be to add a service such as [cloud data](http://wiki.scratch.mit.edu/wiki/Cloud_Data) in *Scratch*.