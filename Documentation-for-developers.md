## List of functions

* [local_webhooks_change_status](#local_webhooks_change_status-serviceid---boolean)
* [local_webhooks_search_services_by_event](#local_webhooks_search_services_by_event-eventname-active---array)
* [local_webhooks_get_record](#local_webhooks_get_record-serviceid---object)
* [local_webhooks_get_list_records](#local_webhooks_get_list_records-limitfrom-limitnum-conditions-sort---array)
* [local_webhooks_get_list_events](#local_webhooks_get_list_events---array)
* [local_webhooks_get_total_count](#local_webhooks_get_total_count---number)
* [local_webhooks_create_record](#local_webhooks_create_record-record---boolean)
* [local_webhooks_update_record](#local_webhooks_update_record-record---boolean)
* [local_webhooks_delete_record](#local_webhooks_delete_record-serviceid---boolean)
* [local_webhooks_delete_all_records](#local_webhooks_delete_all_records---boolean)
* [local_webhooks_create_backup](#local_webhooks_create_backup---string)
* [local_webhooks_restore_backup](#local_webhooks_restore_backup-data-deleterecords---null)
* [local_webhooks_send_request](#local_webhooks_send_request-event-record---array)

### local_webhooks_change_status( $serviceid ) ⇒ `Boolean`

| Param        | Type     | Default | Description |
| ------------ | -------- | ------- | ----------- |
| `$serviceid` | `Number` |         | Service ID  |

Change the status of the service.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$serviceid = 1;
$result = local_webhooks_change_status(serviceid);
var_dump($result); // true or false
```

### local_webhooks_search_services_by_event( $eventname, $active ) ⇒ `Array`

| Param        | Type      | Default | Description                           |
| ------------ | --------- | ------- | ------------------------------------- |
| `$eventname` | `String`  |         | Event name                            |
| `$active`    | `Boolean` | `FALSE` | *(Optional)* Filter by service status |

Search for services that contain the specified event.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$eventname = "\\core\\event\\course_updated";
$result = local_webhooks_search_services_by_event($eventname, false);
var_dump($result); // array
```

### local_webhooks_get_record( $serviceid ) ⇒ `Object`

| Param        | Type     | Default | Description |
| ------------ | -------- | ------- | ----------- |
| `$serviceid` | `Number` |         | Service ID  |

Get the record from the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$serviceid = 1;
$result = local_webhooks_get_record(serviceid);
var_dump($result); // object
```

### local_webhooks_get_list_records( $limitfrom, $limitnum, $conditions, $sort ) ⇒ `Array`

| Param         | Type     | Default | Description                              |
| ------------- | -------- | ------- | ---------------------------------------- |
| `$limitfrom`  | `Number` | `0`     | *(Optional)* Where to start results from |
| `$limitnum`   | `Number` | `0`     | *(Optional)* How many results to return  |
| `$conditions` | `Array`  | `()`    | *(Optional)* Conditions for sampling     |
| `$sort`       | `String` | `id`    | *(Optional)* Sort results by column      |

Get all records from the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$result = local_webhooks_get_list_records($limitfrom = 0, $limitnum = 0, $conditions = array(), $sort = "id");
var_dump($result); // array
```

### local_webhooks_get_list_events( ) ⇒ `Array`

Get a list of all system events.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$result = local_webhooks_get_list_events();
var_dump($result); // array
```

### local_webhooks_get_total_count( ) ⇒ `Number`

Get the total number of records.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$result = local_webhooks_get_total_count();
var_dump($result); // number
```

### local_webhooks_create_record( $record ) ⇒ `Boolean`

| Param             | Type      | Default | Description                                                                  |
| ----------------- | --------- | ------- | ---------------------------------------------------------------------------- |
| `$record`         | `Object`  |         | Information about the service                                                |
| `$record->title`  | `String`  |         | Name of the service                                                          |
| `$record->url`    | `String`  |         | URL of service                                                               |
| `$record->enable` | `Boolean` | `FALSE` | *(Optional)* Status of the service                                           |
| `$record->type`   | `String`  | `json`  | *(Optional)* Outbound packet type.<br />Alternative: `x-www-form-urlencoded` |
| `$record->token`  | `String`  |         | *(Optional)* Token for verification of requests                              |
| `$record->events` | `Array`   |         | *(Optional)* List of observed events                                         |
| `$record->other`  | `String`  |         | *(Optional)* Additional field                                                |

Create an entry in the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$record         = new stdClass();
$record->title  = "External service";
$record->url    = "https://example.domain/webhooks";
$record->events = array(
    "\\core\\event\\course_created" => true,
    "\\core\\event\\course_updated" => true,
    "\\core\\event\\course_deleted" => true
);

$result = local_webhooks_create_record($record);
var_dump($result); // true or false
```

### local_webhooks_update_record( $record ) ⇒ `Boolean`

| Param             | Type      | Default | Description                                     |
| ----------------- | --------- | ------- | ----------------------------------------------- |
| `$record`         | `Object`  |         | Information about the service                   |
| `$record->id`     | `Number`  |         | Service ID                                      |
| `$record->enable` | `Boolean` |         | *(Optional)* Status of the service              |
| `$record->title`  | `String`  |         | *(Optional)* Name of the service                |
| `$record->url`    | `String`  |         | *(Optional)* URL of service                     |
| `$record->type`   | `String`  |         | *(Optional)* Outbound packet type               |
| `$record->token`  | `String`  |         | *(Optional)* Token for verification of requests |
| `$record->events` | `Array`   |         | *(Optional)* List of observed events            |
| `$record->other`  | `String`  |         | *(Optional)* Additional field                   |

Update the record in the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$record = new stdClass();
$record->id = 1;
$record->events = array(
    "\\core\\event\\course_viewed" => true
);

$result = local_webhooks_update_record($record);
var_dump($result); // true or false
```

### local_webhooks_delete_record( $serviceid ) ⇒ `Boolean`

| Param        | Type     | Default | Description |
| ------------ | -------- | ------- | ----------- |
| `$serviceid` | `Number` |         | Service ID  |

Delete the record from the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$serviceid = 1;
$result = local_webhooks_delete_record($serviceid);
var_dump($result); // true or false
```

### local_webhooks_delete_all_records( ) ⇒ `Boolean`

Delete all records from the database.

**Attention!**
Calling the function without warning deletes all data from the database.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$result = local_webhooks_delete_all_records();
var_dump($result); // true or false
```

### local_webhooks_create_backup( ) ⇒ `String`

Create a backup.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$result = local_webhooks_create_backup();
var_dump($result); // string
```

### local_webhooks_restore_backup( $data, $deleterecords ) ⇒ `NULL`

| Param            | Type      | Default | Description                         |
| ---------------- | --------- | ------- | ----------------------------------- |
| `$data`          | `String`  |         | A string with a backup              |
| `$deleterecords` | `Boolean` | `FALSE` | *(Optional)* Delete all records     |

Restore from a backup.

**Attention!**
If `$deleterecords` is set to true, all current records will be deleted without warning.

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

$backup = local_webhooks_create_backup();
$result = local_webhooks_restore_backup($backup, true);
var_dump($result); // NULL
```

### local_webhooks_send_request( $event, $record ) ⇒ `Array`

| Param     | Type     | Default | Description                   |
| --------- | -------- | ------- | ----------------------------- |
| `$event`  | `Array`  |         | Information about the event   |
| `$record` | `Object` |         | Information about the service |

Send the event remotely to the service.
More about
[events](https://docs.moodle.org/dev/Event_2).

Example:
```PHP
require_once($CFG->dirroot . "/local/webhooks/lib.php");

// $event - Processed event
$data   = $event->get_data();
$record = local_webhooks_get_record(1);

$result = local_webhooks_send_request($data, $record);
var_dump($result); // array
```
