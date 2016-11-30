# Theme setup examples

### Override default NVD3 options and palette

All NVD3 charts are built with the same `options` object. Some keys within this object apply to all types, like `height`. Other keys only apply to some chart types; for instance, `yScale` would not be relevant with a pie chart. Here's how to set up your own default options:

This is also where you can add a custom color palette using the `color` key. Pass an array of as many colors as you want. If NVD3 runs out of colors before it has assigned a color to each data series in the chart, it will start over from the beginning of the array.

```
add_filter( 'simplechart_chart_options_override', function( $opts ) {
	return array_merge( $opts, array(
		'height' => 400,
		'color' => array(
			'#83D2E2', // custom
			'#7FBC41', // custom
			'#6F3A8F', // custom
			'#0D73D6', // $blue
			'#DC2A2A', // $red
			'#FFCF1A', // $yellow
			'#FFA500', // $color-rss
			'#5C5C5C', // $gray-dark
			'#CE1312', // $color-youtube
			'#008000', // $color-sms
			'#b77703', // custom
			'#101010', // $black
		),
	) );
} );
```

### Default title, caption, or credit
```
add_filter( 'simplechart_chart_default_metadata', function( $opts ) {
	$opts['credit'] = __( 'Source: The Official Data Source', 'mycoolsite' );
	return $opts;
} );
```

### Custom embed template

You can change the order in which the title, caption, credit and the chart itself are rendered, and add any other HTML you want.

```
function my_simplechart_widget_template( $template, $chart_id ) {
	ob_start();
	?>
		<h3 class='simplechart-title'></h3>
		<p class='simplechart-caption body-copy'></p>
		<div
			class='simplechart-chart'
			style='<?php echo esc_attr( simplechart_inline_style_height( $chart_id ) ); ?>'
		></div>
		<p><em class='simplechart-credit media-credit'></em></p>
	<?php
	return ob_get_clean();
}
add_filter( 'simplechart_widget_template', 'my_simplechart_widget_template', 10, 2 );
```

Some notes about custom templates:

1. The elements with classes `.simplechart-*` serve as placeholders for the title, credit, chart, and caption.
1. The same template is rendered in regular pages and inside `<amp-iframe>` on AMP pages.
1. The `style` attribute of `.simplechart-chart` prevents the page from jumping around when the chart first loads.
  1. `simplechart_inline_style_height( $chart_id )` returns a string like `height:400px`

### When your dev site requires HTTP authentication

This can prevent the embed widget from fetching data to render charts. Here you go:

```
add_filter( 'simplechart_api_http_headers', function( $headers ) {
	// Add basic HTTP auth to dev site
	if ( 'http://mycoolsite.dev' === home_url() ) {
		$headers['Authorization'] = 'Basic ' . base64_encode( 'username:password' );
	}
	return $headers;
} );
```