If anybody wants , they can add the following in the extension :   
   
1. For displaying my pulsating Online/Offline Status in Member Profile [c]./memberlist.php?mode=viewprofile&u={User-ID}[/c] ,   
next to the colored Username, then do the following :   
    1. Make this file [c]memberlist_view_username_append.html[/c]   
at [c]./ext/dark1/memberavatarstatus/styles/all/template/event/[/c] .   
    1. Copy this code into the file : 
```php
{% if MAS_ONLINE %}
	<div style="display: inline;">
		<div class="mas-wrap-status{% if S_ONLINE %} mas-status-online{% endif %}">
			<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if S_ONLINE %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
			</span>
		</div>
	</div>
{% endif %}
```
    1. Save it & it's Done , you may have to purge the cache.   
   
1. For displaying my pulsating Online/Offline Status in Member Profile of the Post in Topic [c]./viewtopic.php?f=7&p={Post-ID}#p{Post-ID}[/c] ,
next to the colored Username, then do the following :   
   1. Make this file [c]viewtopic_body_post_author_after.html[/c]   
at [c]./ext/dark1/memberavatarstatus/styles/all/template/event/[/c] .   
   1. Copy this code into the file :   
```php
{% if MAS_ONLINE %}
	<div style="display: inline;">
		<div class="mas-wrap-status{% if postrow.S_ONLINE and not postrow.S_POST_HIDDEN %} mas-status-online{% endif %}">
			<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if postrow.S_ONLINE and not postrow.S_POST_HIDDEN %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
			</span>
		</div>
	</div>
{% endif %}
```
    1. Save it & it's Done , you may have to purge the cache.   
   
1. For displaying my pulsating Online/Offline Status in Member Profile of the Private Message in UCP [c]./ucp.php?i=pm&p={PM-ID}[/c] ,   
below to the colored Username, then do the following :   
    1. Make this file [c]ucp_pm_viewmessage_rank_before.html[/c]   
at [c]./ext/dark1/memberavatarstatus/styles/all/template/event/[/c] .   
    1. Copy this code into the file :   
```php
{% if MAS_ONLINE %}
	<dd class="profile-posts">
		<strong>Status {L_COLON}</strong>
		<div style="display: inline;">
			<div class="mas-wrap-status{% if S_ONLINE %} mas-status-online{% endif %}">
				<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if S_ONLINE %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
				</span>
			</div>
		</div>
	</dd>
{% endif %}
```
    1. Save it & it's Done , you may have to purge the cache.   
   
   
Best Regards. :+1:   