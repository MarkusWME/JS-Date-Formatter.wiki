# setUseTimezoneManager

[DateFormatter](https://github.com/MarkusWME/JS-Date-Formatter/wiki/DateFormatter) - setUseTimezoneManager

## Description

    void setUseTimezoneManager(boolean use [, function callback])

Tells the **[DateFormatter](https://github.com/MarkusWME/JS-Date-Formatter/wiki/DateFormatter)** if it should use a **[TimezoneManager](https://github.com/MarkusWME/JS-Date-Formatter/wiki/TimezoneManager)** or not. If not the system timezone settings will be used, but exact geolocation timezone strings won't work.

## Parameters

| Parameter | Description |
| --- | --- |
| _use_ | A **boolean** value that tells the **[DateFormatter](https://github.com/MarkusWME/JS-Date-Formatter/wiki/DateFormatter)** if it should use a **[TimezoneManager](https://github.com/MarkusWME/JS-Date-Formatter/wiki/TimezoneManager)** (_true_) or not (_false_). |
| _callback_ | A optional callback that should be executed after the geolocation has been tracked. Therefore the [getCurrentPosition](https://github.com/MarkusWME/JS-Date-Formatter/wiki/TimezoneManager-getCurrentPosition) function of the **[TimezoneManager](https://github.com/MarkusWME/JS-Date-Formatter/wiki/TimezoneManager)** object would be used. |

## Return value

This function doesn't return a value.

## Errors/Exceptions

This function doesn't throw any exception.

## Examples

    var dateFormatter = new DateFormatter();
    dateFormatter.setUseTimezoneManager(false);

This will tell the **[DateFormatter](https://github.com/MarkusWME/JS-Date-Formatter/wiki/DateFormatter)** that no **[TimezoneManager](https://github.com/MarkusWME/JS-Date-Formatter/wiki/TimezoneManager)** should be used.

    var dateFormatter = new DateFormatter();
    dateFormatter.setUseTimezoneManager(true, function() {
        console.log(Geolocation tracked);
    });

This will print the following output when the geolocation has been tracked:

    Geolocation tracked