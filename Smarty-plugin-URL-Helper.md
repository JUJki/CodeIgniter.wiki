# Installion

You just need to create this file in smarty's plugin folder.

## functions.urls.php##

    `/**
     * Smarty plugin
     */

    function **smarty_function_urls**($params, $template)
    {
         if (!function_exists('current_url')) {
            //return error message in case we can't get CI instance
            if (!function_exists('get_instance')) return "Can't get CI instance";
            $CI= &get_instance();
            $CI->load->helper('url');
        }
    
        if ($params['type'] == 'string')
          return uri_string();
        elseif ($params['type'] == 'anchor' && isset($params['url']))
          return anchor($params['url'],$params['text'],$params['attr']);
        elseif ($params['type'] == 'safemail' && isset($params['url']))
          return safe_mailto($params['url'],$params['text'],$params['attr']);
        elseif ($params['type'] == 'mail' && isset($params['url']))
          return mailto($params['url'],$params['text'],$params['attr']);
        elseif ($params['type'] == 'autolink' && isset($params['url']))
          return auto_link($params['url'],(isset($params['mode']))?$params['mode']:'both',($params['new'] == 1) TRUE:FALSE);
        elseif ($params['type'] == 'urltitle' && isset($params['title']))
          return url_title($params['title'],(isset($params['mode']))?$params['mode']:'dash',($params['lower'] == 1)?TRUE:FALSE);
        elseif ($params['type'] == 'prep' && isset($params['url']))
          return prep_url($params['url']);
        elseif ($params['type'] == 'current')
          return current_url();
        elseif ($params['type'] == 'site')
          return site_url($params['url']);
        else
          return base_url();
    }`

****Using****

The plugin supports almost all of the functions that are in the URL helper.

**base_url()**

    {urls}

This will return the base URL.

**current_url()**

    {urls type="current"}

This will return the current URL.

**site_url()**

    {urls type="site" url="forum/page/2"}

Return
http://example.com/forum/page/2
This will return the site URL, and optionally you can pass the segments using url parameter.

**uri_string()**

    {urls type="string"}

This will return the URL segments.

**prep_url()**

    {urls type="prep" url="example.com"}

Return
http://example.com
This will return the URL with http:// if it's missing.

**url_title()**

    {urls type="urltitle" title="What's wrong with CSS?" mode="dash" lower=0}

Return
Whats-wrong-with-CSS
Create a human-friendly URL string. You can use mode parameter to determine the word delimiter, it can be dash or underscore, and you can also pass the lower parameter to lowercase the string, it can be 1 or 0. (If it's 1 then the string will be lowercase)

**auto_link()**

    {urls type="autolink" url="http://example.com" mode="url" new=0}

Return
<a href="http://example.com">http://example.com</a>
Converts URLs and e-mail addresses into links. You can use mode parameter to determine if only emails or urls are converted, or both, it can be email and url. You can also pass the new parameter which determines if the link is opened in a new window or not. (If it's one then the link will be shown in a new window)

**anchor()**

    {urls type="anchor" url="http://example.com" text="Text of link" attr="title='Title'"}

Return
<a href="http://example.com" title="Title">Text of link</a>
Creates a link. You can pass text parameter to define the text of the link, and attr parameter to define the attributes.

**mail()**

    {urls type="mail" url="mail@example.com" text="Text of link" attr="title='Title'"}

Return
<a href="mailto:mail@example.com" title="Title">Text of link</a>
Creates an email link. You can pass text parameter to define the text of the link, and attr parameter to define the attributes.

**safe_mail()**

    {urls type="safemail" url="mail@example.com" text="Text of link" attr="title='Title'"}