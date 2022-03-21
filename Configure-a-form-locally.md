Configuring the form locally is fast and easy.

Contact Form 7 allow us to define some additional settings to the configuration. This is today the last tab of the form.

<img width="1210" alt="Capture d’écran 2022-03-21 à 18 55 59" src="https://user-images.githubusercontent.com/22235605/159334779-ee51e007-418b-4be5-b798-7c89d76a17db.png">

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
