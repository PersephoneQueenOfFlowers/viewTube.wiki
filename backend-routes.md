
<h2>HTML</h2>
<ul>
<li>
<code>GET /</code> <code>StaticPagesController#root</code>
</li>
</ul>
<h2>API Endpoints</h2>
<h3>users</h3>
<ul>
<li><code>GET /api/users</code> - returns videos the logged-in user has uploaded</li>
<li><code>POST /api/users</code> - sign up</li></ul>

<h3>session</h3>
<ul>
<li>
<code>POST /api/session</code> - log in</li>
<li>
<code>DELETE /api/session</code> - log out</li>
</ul>
<h3>videos</h3>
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
<h3>likes</h3>
<ul>
<li>
<code>POST /api/likes</code> - like a video</li>
<li>
<code>DELETE /api/likes/:id</code> - unlike a video</li>
</ul>

<h3>comments</h3>
<ul>
<li>
<code>POST /api/comments</code> - comment on a video</li>
<li>
<code>PATCH /api/comment/:id</code> - update comment</li>
<li>
<code>DELETE /api/comment/:id</code> - delete comment for that video</li>
</ul>

