Welcome to the gettext.php wiki!

# 使い方 (USE THIS FUNCTION)

    if (! extension_loaded('gettext')) {
    	require('gettext.php');
    } else {
    	function N_($message) { return $message; }
    	if (! function_exists('bind_textdomain_codeset')) {
    		function bind_textdomain_codeset($domain, $codeset) { return; }
    	}
    }
