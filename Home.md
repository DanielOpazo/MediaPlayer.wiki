Welcome to the MediaPlayer wiki!

Here are all the commands currently supported.
Currently, the MediaPlayer API is running on port 8081.

<table>
<tr>
<th>request</th><th>parameters</th><th>return</th><th>description</th><th>example</th>
</tr>
<tr>
<td><em>/browse</em></td><td><strong>dir</strong> - the path of the directory to browse</td><td>JSON object containing the directory listing. Each object has a string name, and a value signifying if it is a file or directory. 1 = file, 2 = directory. Example: {"movie.mkv":1}</td><td>browse a directory, and view only the media files and directories</td><td><em>/browse?dir=/home/username/Videos</em></td>
</tr>
<tr>
<td><em>/command/close</em></td><td>none</td><td>none</td><td>close the vlc instance</td><td><em>/command/close</em></td>
</tr>
<tr>
<td><em>/command/play</em></td><td><strong>media</strong> - name of the file to play</td><td>none</td><td>Play a new media file</td><td><em>/command/play?media=/home/username/Videos/movie.mkv</em></td>
</tr>
<tr>
<td><em>/command/stop</em></td><td>none</td><td>none</td><td>stop the currently playing media</td><td><em>/command/stop</em></td>
</tr>
<tr>
<td></td><td></td><td></td><td></td><td></td>
</tr>
</table>