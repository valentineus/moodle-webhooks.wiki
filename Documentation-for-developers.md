## List of functions

* [local_webhooks_change_status](#local_webhooks_change_status-serviceid---boolean)
* [local_webhooks_search_services_by_event](#local_webhooks_search_services_by_event-eventname-active---array)
* local_webhooks_get_record
* local_webhooks_get_list_records
* local_webhooks_get_list_events
* local_webhooks_create_record
* local_webhooks_update_record
* local_webhooks_delete_record
* local_webhooks_delete_all_records
* local_webhooks_create_backup
* local_webhooks_restore_backup
* local_webhooks_send_request

### local_webhooks_change_status( $serviceid ) ⇒ <code>Boolean</code>

| Param                   | Type                | Default | Description        |
| ----------------------- | ------------------- | ------- | ------------------ |
| <code>$serviceid</code> | <code>Number</code> |         | Service identifier |

Change the status of the service.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$serviceid = 1;
$result = local_webhooks_change_status(serviceid);
var_dump($result); // true or false
```

### local_webhooks_search_services_by_event( $eventname, $active ) ⇒ <code>Array</code>

| Param                   | Type                 | Default            | Description              |
| ----------------------- | -------------------- | ------------------ | ------------------------ |
| <code>$eventname</code> | <code>String</code>  |                    | Event name               |
| <code>$active</code>    | <code>Boolean</code> | <code>false</code> | Filter by service status |

Search for services that contain the specified event.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$eventname = "\\core\\event\\course_updated";
$result = local_webhooks_search_services_by_event($eventname, false);

var_dump($result);

/**
 * array(1) {
 *   [0]=>
 *   object(stdClass)#12555 (8) {
 *     ["id"]=>
 *     string(1) "1"
 *     ["enable"]=>
 *     string(1) "1"
 *     ["title"]=>
 *     string(16) "External service"
 *     ["url"]=>
 *     string(59) "https://example.domain/local/webhooks/editservice.php"
 *     ["type"]=>
 *     string(4) "json"
 *     ["token"]=>
 *     string(0) ""
 *     ["events"]=>
 *     array(1) {
 *       ["\core\event\course_updated"]=>
 *       string(1) "1"
 *     }
 *     ["other"]=>
 *     string(0) ""
 *   }
 * }
 */
```