Configuring the form locally is fast and easy.

Contact Form 7 allow us to define some additional settings to the configuration.

## Enable a form and define the webhook

```
reinerouge_enabled: true
reinerouge_webhook_url: https://xxx.domain.com/coreg_c(CID)-s(SID)-key(KEY)/
reinerouge_fields_other: &variable1=fixed_value1&variable2=fixed_value2
```

## Disable exporting the form

Although it is disabled as default, it can be manually defined. This is the suggested way to disable the exportation.

```
reinerouge_enabled: false
```
