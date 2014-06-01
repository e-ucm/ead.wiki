This system deals with auto-updates of the application. It is managed by the
  {@link es.eucm.ead.editor.control.Controller}. The whole update process
  starts by invoking {@link #startUpdateProcess()}. This method checks if
  update is enabled (the system can be disabled through a user preference), and
  if so, triggers an update process that is composed of 4 phases:<br/>
  
  <ol>
  <li><b> {@link #downloadUpdateInfo()}</b>. Tries to retrieve the update.json
  file with info about the latest release remotely. This actually generates a
  network request, encapsulated as a
  {@link es.eucm.ead.editor.control.background.BackgroundTask}. The update
  process stops until response to the request is obtained from
  {@link es.eucm.network.requests.RequestHelper}.</li>
  <li><b>
  {@link #checkUpdateNeeded(es.eucm.ead.editor.control.appdata.UpdateInfo)}
  </b>If (1) succeeds, it invokes
  {@link #checkUpdateNeeded(es.eucm.ead.editor.control.appdata.UpdateInfo)}
  with the {@link es.eucm.ead.editor.control.appdata.UpdateInfo} object
  retrieved by the {@link es.eucm.network.requests.RequestHelper}. This method
  compares the remote app version read with the one stored in this application.
  If local version < remote version, the process continues</li>
  <li><b>{@link #askUserConfirmation(String)}</b>If update is needed, asks the
  user for a confirmation through a dialog. The process stops until the user
  confirms or denies the update. If the user confirms the update, this method
  invokes the last phase:</li>
  <li><b>{@link #update(String)}. </b>The update system requests the
  {@link es.eucm.ead.editor.control.Controller} to open a browser with the page
  for downloading the new application bundle, which was specified in the
  {@link es.eucm.ead.editor.control.appdata.UpdateInfo} object.</li>
  </ol>