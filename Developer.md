Here are all the functions included.

# Functions

## [SERVER] NoClip.Store.Core.Check()
**Description:** Has the server check against the API for any new purchases. Calls the NoClipStoreCheck hook internally.

## [SERVER] NoClip.Store.Core.Error(error)
**Description:** Has the server check against the API for any new purchases. Calls the NoClipStoreCheck hook internally.
**Arguments:**
| Arguments | Type | Description |
| ---------- | ------ | ------ |
| error | string | The error message |

## [SERVER] NoClip.Store.Core.Notification(msg, ply)
**Description:** Send a notification to a client. This will respect the queue. ply can also be player.GetAll() or a table of players with the intent of mass sending the message.
**Arguments:**
| Arguments | Type | Description |
| ---------- | ------ | ------ |
| msg | string | The message to send |
| ply | entity/table | The player(s) to send the message to |

## [SERVER] NoClip.Store.Core.EventProcess(data)
**Description:** Used to process an event from the data given by the API. If you want to process custom actions on an event, use `NoClipStorePostEventProcess` instead.
**Arguments:**
| Arguments | Type | Description |
| ---------- | ------ | ------ |
| data | table | The data given by the API |

## [SERVER] NoClip.Store.Core.EventMarkProcessed(eventID)
**Description:** Used to mark an event as processed with the API. Removing it from the queue.
**Arguments:**
| Arguments | Type | Description |
| ---------- | ------ | ------ |
| eventID  | string| The unique ID for this event |

## [CLIENT] NoClip.Store.UI.Notification(msg)
**Description:** Render a new notification to the client. This function does not respect the queue.
**Arguments:**
| Arguments | Type | Description |
| ---------- | ------ | ------ |
| msg | string| The message to show |

## [CLIENT] NoClip.Store.Notifications.Next()
**Description:** Have the next notification in the queue show. If a notification is already active, this will silently fail.