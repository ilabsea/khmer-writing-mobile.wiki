Welcome to the khmer-writing-mobile wiki!

# Rest API
You can get your grades by querying

- /api/v1/grades

```json
[{"id": 1,"name": "ថ្នាក់ទី ១","created_at": "2017-03-07T01:48:43.000Z","updated_at": "2017-03-07T01:48:43.000Z","code": 1
}]
```

You can get your lessons by querying
- /api/v1/grades/:grade_id/lessons

```json
[{"id": 7,"name": "របៀបគូសបន្ទាត់ និងខ្សែកោង","grade_id": 1,"created_at": "2017-05-08T07:05:45.000Z","updated_at": "2017-05-08T07:05:45.000Z","khmer_numeric": "១","background": "1"}]
```

You can get writing method by querying
- /api/v1/writing_methods

```json
[{"id": 1,"name": "របៀបសរសេរ","icon": "how-to-write","created_at": "2017-03-07T01:48:43.000Z","updated_at": "2017-03-07T01:48:43.000Z","code": 1}]
```

You can get lesson content by querying
- /api/v1/lessons/lesson_id/contents

```json
[{"id": 810,"content": "image1","writing_method_id": 4,"lesson_id": 72,"created_at": "2017-05-12T04:23:55.000Z","updated_at": "2017-05-12T04:23:55.000Z","content_in_khmer": "","image_clue": {"url": "/uploads/clue/clue_12.png"},"audio": {"url": null},"image": {"url": "/uploads/image/image_123.png"},
"image_answer": {"url": "/uploads/answer/answer_123.png"
}}]
```

# Additional information

Khmer Writing application requires user to download the contents from server. Since the contents are around 150mb which may affect the download time and missing some files while downloading especially audio file. To make the application work offline with the full content, we do as following:

We download the contents on a device and we start to copy the content from the device in Android/ilabsea.instedd.khmerwriting to another devices. Lastly, we should start the application and go to setting to download the database. After the download, the application will work offline. 