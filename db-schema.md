
## users

<table role="table">
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>



<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>username</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>email</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>password_digest</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>session_token</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>
<ul>
<li>index on <code>username, unique: true</code>
</li>
<li>index on <code>email, unique: true</code>
</li>
<li>index on <code>session_token, unique: true</code>
</li>
</ul>

## videos

<table role="table">
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>url</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>title</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>description</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>author_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>author_id</code> references <code>users</code>
</li>
<li>index on <code>author_id</code>
</li>
</ul>
<h2>
likes
</h2>
<table role="table">
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>user_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>video_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>user_id</code> references <code>users</code>
</li>
<li>
<code>video_id</code> references <code>video</code>
</li>
<li>index on <code>[:video_id, :user_id], unique: true</code>
</li>
</ul>
<p>// We don't need a separate index for <code>video_id</code> or <code>user_id</code> because the first index adds it for us.</p>

<h2>
comments
</h2>
<table role="table">
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>user_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>video_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>body</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>
<ul>
<li>
<code>user_id</code> references <code>users</code>
</li>
<li>
<code>video_id</code> references <code>video</code>
</li>
<li>index on <code>[:video_id, :user_id], unique: true</code>
</li>
</ul>

