This app adds Shotgun awareness to Hiero's export dialog for sequences.

When this app activates itself it registers a bunch of changes with the Hiero export dialog:

<center>
![Export Dialog](images/export_window.png)
</center>

The first thing to notice is the new processor that is registered:

<center>
![Processor](images/processor.png)
</center>

When you click on this processor, there are some new things to notice.

At the top of the dialog, there is extra UI that helps control how shots get created/updated in Shotgun as a result of exporting the sequence:

<center>
![Shotgun UI](images/shotgun_ui.png)
</center>

By adjusting the dropdowns you can map various Hiero tags into Shotgun shot statuses and shot task templates.  Thus via Hiero's tagging workflow you can set a Shotgun shot to being in progress or setup the tasks for the Shot for a green screen, cg extra, or whatever makes sense for your configuration.  This UI is populated via a hook and is easy to configure for extra functionality.

There are also options to control collating track items together that mirror Hiero's built in logic.  If you have multiple items that make up a shot (either overlapping, on different tracks or with the same shot name on multiple tracks) then you should turn these options on.

Below the Shotgun UI is the standard paths dialog.  There are three items that are added to Shots via Hiero by default... a default Nuke script, a default Nuke write location, and a default location for a plate transcode.  The locations of these items are determined by the app configuration and can make full use of the templating system:

<center>
![Paths](images/paths.png)
</center>

There is also a new task type registered, "Shotgun Transcode Images".  This is a subclass of the standard Hiero transcoding task, which will register the results of the transcode in Shotgun.  The registration is implemented as a hook, and the default hook will create a Screening Room compatible Version in Shotgun for the plate, linked to the Shot.

When the export is run, there will be some extra tasks that show up in the export queue:

<center>
![Export Queue](images/export_queue.png)
</center>

Each shot will run a ShotgunShotUpdater tasks that is responsible for creating the Shot in shotgun and creating the full Shot structure specified in the schema configuration:

<center>
![Finder](images/finder.png)
</center>

The name of the Hiero sequence will be used for the sequence name, and the shots will have their cut info filled in (Cut Order, Head In, Cut In, Cut Out, Tail Out, Cut Duration, and Working Duration).  In addition if poster frames were selected for the sequence or the items that make up the shot, they will be uploaded as the thumbnails for the shots.