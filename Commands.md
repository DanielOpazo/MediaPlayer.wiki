Here are all the commands currently supported.
Currently, the MediaPlayer API is running on port 8081.

<table>
<tr>
<th>request (HTTP GET)</th><th>parameters</th><th>return</th><th>description</th><th>example</th>
</tr>
<tr>
<td><em>/browse</em></td><td><strong>dir</strong> - the path of the directory to browse</td><td>JSON object containing the directory listing. <a href="https://github.com/DanielOpazo/MediaPlayer/wiki/JSON-Schema#command-browse">Object Schema</a></td><td>browse a directory, and view only the media files and directories</td><td><em>/browse?dir=/home/username/Videos</em></td>
</tr>
<tr>
<td><em>/command/close</em></td><td>none</td><td>none</td><td>close the vlc instance</td><td><em>/command/close</em></td>
</tr>
<tr>
<td><em>/command/discover</em></td><td>none</td><td>the name of the media player</td><td>respond to discovery request from a client</td><td><em>/command/discover</em></td>
</tr>
<tr>
<td><em>/command/fullscreen</em></td><td>none</td><td>none</td><td>toggle fullscreen</td><td><em>/command/fullscreen</em></td>
</tr>
<tr>
<td><em>/command/pause</em></td><td>none</td><td>none</td><td>toggle pause/play</td><td><em>/command/pause</em></td>
</tr>
<tr>
<td><em>/command/play</em></td><td><strong>media</strong> - name of the file to play</td><td>none</td><td>Play a new media file</td><td><em>/command/play?media=/home/username/Videos/movie.mkv</em></td>
</tr>
<tr>
<td><em>/command/seek</em></td><td><strong>seconds</strong> - second to seek to in the file</td><td>none</td><td>play the video starting from the specified time</td><td><em>/command/seek?seconds=100</em></td>
</tr>
<tr>
<td><em>/command/status</em></td><td>none</td><td>JSON object containing the VLC status. <a href="https://github.com/DanielOpazo/MediaPlayer/wiki/JSON-Schema#command-status">Object Schema</a></td><td>get status object from vlc instance</td><td><em>/command/status</em></td>
</tr>
<tr>
<td><em>/command/stop</em></td><td>none</td><td>none</td><td>stop the currently playing media</td><td><em>/command/stop</em></td>
</tr>
<tr>
<td><em>/command/volume</em></td><td><strong>val</strong> - volume level <0-512></td><td>none</td><td>set the VLC volume</td><td><em>/command/volume?val=400</em></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td>
</tr>
</table>