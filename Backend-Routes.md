# Backend Routes 
<h2>HTML</h2>
<ul>
<li>
<code>GET /</code> <code>StaticPagesController#root</code>
</li>
</ul>
<h2>API Endpoints</h2>
<h3>users</h3>
<ul>
<li><code>GET /api/users</code> - returns the user information of videos for that user and for the User Search feature</li>
<li><code>POST /api/users</code> - sign up</li></ul>

<h3>
<code>session</code>
</h3>
<ul>
<li>
<code>POST /api/session</code> - log in</li>
<li>
<code>DELETE /api/session</code> - log out</li>
</ul>
<h3><code>videos</code></h3>
<ul>
<li>
<code>GET /api/videos</code> - returns relevant videos (filtered by <code>data</code>/<code>params</code>)</li>
<li>
<code>GET /api/videos/:id</code> - returns the video with the specified id</li>
<li>
<code>POST /api/videos</code> - uploads a video</li>
<li>
<code>DELETE /api/videos/:id</code> - deletes a video</li>
</ul>
<h3><code>likes</code></h3>
<ul>
<li>
<code>POST /api/likes</code> - like a video</li>
<li>
<code>DELETE /api/likes/:id</code> - unlike a video</li>
</ul>
<p>Note: likes does not include a <code>GET</code> route because we will have these routes render the <code>api/videos/show.json.jbuilder</code> view.</p>

