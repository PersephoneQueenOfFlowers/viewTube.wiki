# Postgres Database Schema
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
<td align="left"><code>body</code></td>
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
<a id="user-content-likes" class="anchor" href="#likes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>likes</code>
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
<a id="user-content-likes" class="anchor" href="#likes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><code>likes</code>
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

