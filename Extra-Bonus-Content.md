If anybody wants , they can add the following in the extension :   
   
1. For displaying my pulsating Online/Offline Status in Member Profile `./memberlist.php?mode=viewprofile&u={User-ID}` ,   
next to the colored Username, then do the following :   
>1. Make this file `memberlist_view_username_append.html`   
> at `./ext/dark1/memberavatarstatus/styles/all/template/event/` .   
>2. Copy this code into the file : 
> ```twig
> {% if MAS_ONLINE %}
> 	<div style="display: inline;">
> 		<div class="mas-wrap-status{% if S_ONLINE %} mas-status-online{% endif %}">
> 			<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if S_ONLINE %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
> 			</span>
> 		</div>
> 	</div>
> {% endif %}
> ```
>3. Save it & it's Done , you may have to purge the cache.   
2. For displaying my pulsating Online/Offline Status in Member Profile of the Post in Topic `./viewtopic.php?f=7&p={Post-ID}#p{Post-ID}` ,   
next to the colored Username, then do the following :   
>1. Make this file `viewtopic_body_post_author_after.html`   
> at `./ext/dark1/memberavatarstatus/styles/all/template/event/` .   
>2. Copy this code into the file :   
> ```twig
> {% if MAS_ONLINE %}
> 	<div style="display: inline;">
> 		<div class="mas-wrap-status{% if postrow.S_ONLINE and not postrow.S_POST_HIDDEN %} mas-status-online{% endif %}">
> 			<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if postrow.S_ONLINE and not postrow.S_POST_HIDDEN %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
> 			</span>
> 		</div>
> 	</div>
> {% endif %}
> ```
>3. Save it & it's Done , you may have to purge the cache.   
3. For displaying my pulsating Online/Offline Status in Member Profile of the Private Message in UCP `./ucp.php?i=pm&p={PM-ID}` ,   
below to the colored Username, then do the following :   
>1. Make this file `ucp_pm_viewmessage_rank_before.html`   
> at `./ext/dark1/memberavatarstatus/styles/all/template/event/` .   
>2. Copy this code into the file :   
> ```twig
> {% if MAS_ONLINE %}
> 	<dd class="profile-posts">
> 		<strong>Status {L_COLON}</strong>
> 		<div style="display: inline;">
> 			<div class="mas-wrap-status{% if S_ONLINE %} mas-status-online{% endif %}">
> 				<span class="mas-status-dot mas-color" style="margin-bottom: 3px;" title="{% if S_ONLINE %}{{ lang('ONLINE') }}{% else %}{{ lang('OFFLINE') }}{% endif %}">
> 				</span>
> 			</div>
> 		</div>
> 	</dd>
> {% endif %}
> ```
>3. Save it & it's Done , you may have to purge the cache.   
   
   
Best Regards. :+1:   