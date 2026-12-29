Last updated: 2026-12-02

# مكتبة boto3 للغة APL

حزمة أمازون AWS الرسمية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `boto3`.

## التثبيت

```
عمار مكتبة تحميل boto3
```

أو من داخل مشروعك:

```apl
استورد boto3
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `boto3`، فلازم تكون متسطبة:

```
pip install boto3
```

## الكلمات اللي بتضيفها

**241 عنصراً عربياً** (الدوال: 222، الثوابت: 19).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بوتو3_دوكس_أساس_أساس_دوكومينتير` | `boto3.docs.base.BaseDocumenter` | دالة |
| `بوتو3_دوكس_أساس_نيستيد_دوكومينتير` | `boto3.docs.base.NestedDocumenter` | دالة |
| `بوتو3_دوكس_اتر_دوكومينت_اتريبوت` | `boto3.docs.attr.document_attribute` | دالة |
| `بوتو3_دوكس_اتر_دوكومينت_ريفيرينك` | `boto3.docs.attr.document_reference` | دالة |
| `بوتو3_دوكس_اتر_دوكومينت_يدينتيفير` | `boto3.docs.attr.document_identifier` | دالة |
| `بوتو3_دوكس_اتر_ريساورك_شاب_دوكومينتير` | `boto3.docs.attr.ResourceShapeDocumenter` | دالة |
| `بوتو3_دوكس_اكتيون_اكتيون_دوكومينتير` | `boto3.docs.action.ActionDocumenter` | دالة |
| `بوتو3_دوكس_اكتيون_اكتيون_دوكومينتير_دوكومينت_اكتيونس` | `boto3.docs.action.ActionDocumenter.document_actions` | دالة |
| `بوتو3_دوكس_اكتيون_دوكومينت_اكتيون` | `boto3.docs.action.document_action` | دالة |
| `بوتو3_دوكس_اكتيون_دوكومينت_حمّل_ريلود_اكتيون` | `boto3.docs.action.document_load_reload_action` | دالة |
| `بوتو3_دوكس_جينيرات_دوكس` | `boto3.docs.generate_docs` | دالة |
| `بوتو3_دوكس_دوكسترينج_اتريبوت_دوكسترينج` | `boto3.docs.docstring.AttributeDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_اكتيون_دوكسترينج` | `boto3.docs.docstring.ActionDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_باتش_اكتيون_دوكسترينج` | `boto3.docs.docstring.BatchActionDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_حمّل_ريلود_دوكسترينج` | `boto3.docs.docstring.LoadReloadDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_ريساورك_ويتير_دوكسترينج` | `boto3.docs.docstring.ResourceWaiterDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_ريفيرينك_دوكسترينج` | `boto3.docs.docstring.ReferenceDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_سوب_ريساورك_دوكسترينج` | `boto3.docs.docstring.SubResourceDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_كوليكتيون_دوكسترينج` | `boto3.docs.docstring.CollectionDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_كوليكتيون_ميثود_دوكسترينج` | `boto3.docs.docstring.CollectionMethodDocstring` | دالة |
| `بوتو3_دوكس_دوكسترينج_يدينتيفير_دوكسترينج` | `boto3.docs.docstring.IdentifierDocstring` | دالة |
| `بوتو3_دوكس_ريساورك_ريساورك_دوكومينتير` | `boto3.docs.resource.ResourceDocumenter` | دالة |
| `بوتو3_دوكس_ريساورك_ريساورك_دوكومينتير_دوكومينت_ريساورك` | `boto3.docs.resource.ResourceDocumenter.document_resource` | دالة |
| `بوتو3_دوكس_ريساورك_سيرفيك_ريساورك_دوكومينتير` | `boto3.docs.resource.ServiceResourceDocumenter` | دالة |
| `بوتو3_دوكس_سوبريساورك_دوكومينت_سوب_ريساورك` | `boto3.docs.subresource.document_sub_resource` | دالة |
| `بوتو3_دوكس_سوبريساورك_سوب_ريساورك_دوكومينتير` | `boto3.docs.subresource.SubResourceDocumenter` | دالة |
| `بوتو3_دوكس_سوبريساورك_سوب_ريساورك_دوكومينتير_دوكومينت_سوب_ريساورسيس` | `boto3.docs.subresource.SubResourceDocumenter.document_sub_resources` | دالة |
| `بوتو3_دوكس_سيرفيك_سيرفيك_دوكومينتير` | `boto3.docs.service.ServiceDocumenter` | دالة |
| `بوتو3_دوكس_سيرفيك_سيرفيك_دوكومينتير_دوكومينت_سيرفيك` | `boto3.docs.service.ServiceDocumenter.document_service` | دالة |
| `بوتو3_دوكس_سيرفيك_سيرفيك_دوكومينتير_ريساورك_سيكتيون` | `boto3.docs.service.ServiceDocumenter.resource_section` | دالة |
| `بوتو3_دوكس_سيرفيك_سيرفيك_دوكومينتير_كلينت_ابي` | `boto3.docs.service.ServiceDocumenter.client_api` | دالة |
| `بوتو3_دوكس_كلينت_بوتو_3_كلينت_دوكومينتير` | `boto3.docs.client.Boto3ClientDocumenter` | دالة |
| `بوتو3_دوكس_كوليكتيون_دوكومينت_باتش_اكتيون` | `boto3.docs.collection.document_batch_action` | دالة |
| `بوتو3_دوكس_كوليكتيون_دوكومينت_كوليكتيون_ميثود` | `boto3.docs.collection.document_collection_method` | دالة |
| `بوتو3_دوكس_كوليكتيون_دوكومينت_كوليكتيون_وبجيكت` | `boto3.docs.collection.document_collection_object` | دالة |
| `بوتو3_دوكس_كوليكتيون_كوليكتيون_دوكومينتير` | `boto3.docs.collection.CollectionDocumenter` | دالة |
| `بوتو3_دوكس_كوليكتيون_كوليكتيون_دوكومينتير_دوكومينت_كوليكتيونس` | `boto3.docs.collection.CollectionDocumenter.document_collections` | دالة |
| `بوتو3_دوكس_ميثود_دوكومينت_موديل_دريفين_ريساورك_ميثود` | `boto3.docs.method.document_model_driven_resource_method` | دالة |
| `بوتو3_دوكس_وتيلس_أضف_ريساورك_نوع_وفيرفيو` | `boto3.docs.utils.add_resource_type_overview` | دالة |
| `بوتو3_دوكس_وتيلس_جلب_ريساورك_بوبليك_اكتيونس` | `boto3.docs.utils.get_resource_public_actions` | دالة |
| `بوتو3_دوكس_وتيلس_جلب_ريساورك_يجنور_بارامس` | `boto3.docs.utils.get_resource_ignore_params` | دالة |
| `بوتو3_دوكس_وتيلس_جلب_يدينتيفير_ارجس_فور_سيجناتور` | `boto3.docs.utils.get_identifier_args_for_signature` | دالة |
| `بوتو3_دوكس_وتيلس_جلب_يدينتيفير_ديسكريبتيون` | `boto3.docs.utils.get_identifier_description` | دالة |
| `بوتو3_دوكس_وتيلس_جلب_يدينتيفير_قيم_فور_يكسامبل` | `boto3.docs.utils.get_identifier_values_for_example` | دالة |
| `بوتو3_دوكس_وتيلس_يس_ريساورك_اكتيون` | `boto3.docs.utils.is_resource_action` | دالة |
| `بوتو3_دوكس_ويتير_دوكومينت_ريساورك_ويتير` | `boto3.docs.waiter.document_resource_waiter` | دالة |
| `بوتو3_دوكس_ويتير_ويتير_ريساورك_دوكومينتير` | `boto3.docs.waiter.WaiterResourceDocumenter` | دالة |
| `بوتو3_دوكس_ويتير_ويتير_ريساورك_دوكومينتير_دوكومينت_ريساورك_ويتيرس` | `boto3.docs.waiter.WaiterResourceDocumenter.document_resource_waiters` | دالة |
| `بوتو3_دينامودب_أنواع_بيناري` | `boto3.dynamodb.types.Binary` | دالة |
| `بوتو3_دينامودب_أنواع_نوع_ديسيرياليزير` | `boto3.dynamodb.types.TypeDeserializer` | دالة |
| `بوتو3_دينامودب_أنواع_نوع_ديسيرياليزير_ديسيرياليز` | `boto3.dynamodb.types.TypeDeserializer.deserialize` | دالة |
| `بوتو3_دينامودب_أنواع_نوع_سيرياليزير` | `boto3.dynamodb.types.TypeSerializer` | دالة |
| `بوتو3_دينامودب_أنواع_نوع_سيرياليزير_سيرياليز` | `boto3.dynamodb.types.TypeSerializer.serialize` | دالة |
| `بوتو3_دينامودب_تابل_باتش_وريتير` | `boto3.dynamodb.table.BatchWriter` | دالة |
| `بوتو3_دينامودب_تابل_باتش_وريتير_احذف_عنصر` | `boto3.dynamodb.table.BatchWriter.delete_item` | دالة |
| `بوتو3_دينامودب_تابل_باتش_وريتير_بوت_عنصر` | `boto3.dynamodb.table.BatchWriter.put_item` | دالة |
| `بوتو3_دينامودب_تابل_تابل_ريساورك` | `boto3.dynamodb.table.TableResource` | دالة |
| `بوتو3_دينامودب_تابل_تابل_ريساورك_باتش_وريتير` | `boto3.dynamodb.table.TableResource.batch_writer` | دالة |
| `بوتو3_دينامودب_تابل_ريجيستير_تابل_ميثودس` | `boto3.dynamodb.table.register_table_methods` | دالة |
| `بوتو3_دينامودب_ترانسفورم_انسخ_دينامودب_بارامس` | `boto3.dynamodb.transform.copy_dynamodb_params` | دالة |
| `بوتو3_دينامودب_ترانسفورم_باراميتير_ترانسفورمير` | `boto3.dynamodb.transform.ParameterTransformer` | دالة |
| `بوتو3_دينامودب_ترانسفورم_باراميتير_ترانسفورمير_ترانسفورم` | `boto3.dynamodb.transform.ParameterTransformer.transform` | دالة |
| `بوتو3_دينامودب_ترانسفورم_ترانسفورماتيون_ينجيكتور` | `boto3.dynamodb.transform.TransformationInjector` | دالة |
| `بوتو3_دينامودب_ترانسفورم_ترانسفورماتيون_ينجيكتور_ينجيكت_اتريبوت_قيمة_اوتبوت` | `boto3.dynamodb.transform.TransformationInjector.inject_attribute_value_output` | دالة |
| `بوتو3_دينامودب_ترانسفورم_ترانسفورماتيون_ينجيكتور_ينجيكت_اتريبوت_قيمة_ينبوت` | `boto3.dynamodb.transform.TransformationInjector.inject_attribute_value_input` | دالة |
| `بوتو3_دينامودب_ترانسفورم_ترانسفورماتيون_ينجيكتور_ينجيكت_شرط_يكسبريسيونس` | `boto3.dynamodb.transform.TransformationInjector.inject_condition_expressions` | دالة |
| `بوتو3_دينامودب_ترانسفورم_دينامو_DB_هيغ_ليفيل_ريساورك` | `boto3.dynamodb.transform.DynamoDBHighLevelResource` | دالة |
| `بوتو3_دينامودب_ترانسفورم_ريجيستير_هيغ_ليفيل_ينتيرفاك` | `boto3.dynamodb.transform.register_high_level_interface` | دالة |
| `بوتو3_دينامودب_ترانسفورم_شرط_يكسبريسيون_ترانسفورماتيون` | `boto3.dynamodb.transform.ConditionExpressionTransformation` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر` | `boto3.dynamodb.conditions.Attr` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_اتريبوت_نوع` | `boto3.dynamodb.conditions.Attr.attribute_type` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_حجم` | `boto3.dynamodb.conditions.Attr.size` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_نوت_يكسيستس` | `boto3.dynamodb.conditions.Attr.not_exists` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_ني` | `boto3.dynamodb.conditions.Attr.ne` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_يحتوي` | `boto3.dynamodb.conditions.Attr.contains` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_يس_ين` | `boto3.dynamodb.conditions.Attr.is_in` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتر_يكسيستس` | `boto3.dynamodb.conditions.Attr.exists` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس` | `boto3.dynamodb.conditions.AttributeBase` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_بيتوين` | `boto3.dynamodb.conditions.AttributeBase.between` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_بيجينس_ويث` | `boto3.dynamodb.conditions.AttributeBase.begins_with` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_جت` | `boto3.dynamodb.conditions.AttributeBase.gt` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_جت_2` | `boto3.dynamodb.conditions.AttributeBase.gte` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_لت` | `boto3.dynamodb.conditions.AttributeBase.lt` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_لت_2` | `boto3.dynamodb.conditions.AttributeBase.lte` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_أساس_يق` | `boto3.dynamodb.conditions.AttributeBase.eq` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_نوت_يكسيستس` | `boto3.dynamodb.conditions.AttributeNotExists` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_نوع` | `boto3.dynamodb.conditions.AttributeType` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اتريبوت_يكسيستس` | `boto3.dynamodb.conditions.AttributeExists` | دالة |
| `بوتو3_دينامودب_كونديتيونس_اند` | `boto3.dynamodb.conditions.And` | دالة |
| `بوتو3_دينامودب_كونديتيونس_بويلت_شرط_يكسبريسيون` | `boto3.dynamodb.conditions.BuiltConditionExpression` | دالة |
| `بوتو3_دينامودب_كونديتيونس_بيتوين` | `boto3.dynamodb.conditions.Between` | دالة |
| `بوتو3_دينامودب_كونديتيونس_بيجينس_ويث` | `boto3.dynamodb.conditions.BeginsWith` | دالة |
| `بوتو3_دينامودب_كونديتيونس_جريتير_ثان` | `boto3.dynamodb.conditions.GreaterThan` | دالة |
| `بوتو3_دينامودب_كونديتيونس_جريتير_ثان_يكوالس` | `boto3.dynamodb.conditions.GreaterThanEquals` | دالة |
| `بوتو3_دينامودب_كونديتيونس_حجم` | `boto3.dynamodb.conditions.Size` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_أساس` | `boto3.dynamodb.conditions.ConditionBase` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_أساس_جلب_يكسبريسيون` | `boto3.dynamodb.conditions.ConditionBase.get_expression` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_اتريبوت_أساس` | `boto3.dynamodb.conditions.ConditionAttributeBase` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_يكسبريسيون_بويلدير` | `boto3.dynamodb.conditions.ConditionExpressionBuilder` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_يكسبريسيون_بويلدير_بويلد_يكسبريسيون` | `boto3.dynamodb.conditions.ConditionExpressionBuilder.build_expression` | دالة |
| `بوتو3_دينامودب_كونديتيونس_شرط_يكسبريسيون_بويلدير_ريسيت` | `boto3.dynamodb.conditions.ConditionExpressionBuilder.reset` | دالة |
| `بوتو3_دينامودب_كونديتيونس_كومباريسون_شرط` | `boto3.dynamodb.conditions.ComparisonCondition` | دالة |
| `بوتو3_دينامودب_كونديتيونس_ليس_ثان` | `boto3.dynamodb.conditions.LessThan` | دالة |
| `بوتو3_دينامودب_كونديتيونس_ليس_ثان_يكوالس` | `boto3.dynamodb.conditions.LessThanEquals` | دالة |
| `بوتو3_دينامودب_كونديتيونس_مفتاح` | `boto3.dynamodb.conditions.Key` | دالة |
| `بوتو3_دينامودب_كونديتيونس_نوت` | `boto3.dynamodb.conditions.Not` | دالة |
| `بوتو3_دينامودب_كونديتيونس_نوت_يكوالس` | `boto3.dynamodb.conditions.NotEquals` | دالة |
| `بوتو3_دينامودب_كونديتيونس_ور` | `boto3.dynamodb.conditions.Or` | دالة |
| `بوتو3_دينامودب_كونديتيونس_يحتوي` | `boto3.dynamodb.conditions.Contains` | دالة |
| `بوتو3_دينامودب_كونديتيونس_يكوالس` | `boto3.dynamodb.conditions.Equals` | دالة |
| `بوتو3_دينامودب_كونديتيونس_ين` | `boto3.dynamodb.conditions.In` | دالة |
| `بوتو3_ريساورسيس_أساس_ريساورك_ميتا` | `boto3.resources.base.ResourceMeta` | دالة |
| `بوتو3_ريساورسيس_أساس_ريساورك_ميتا_انسخ` | `boto3.resources.base.ResourceMeta.copy` | دالة |
| `بوتو3_ريساورسيس_أساس_سيرفيك_ريساورك` | `boto3.resources.base.ServiceResource` | دالة |
| `بوتو3_ريساورسيس_اكتيون_باتش_اكتيون` | `boto3.resources.action.BatchAction` | دالة |
| `بوتو3_ريساورسيس_اكتيون_سيرفيك_اكتيون` | `boto3.resources.action.ServiceAction` | دالة |
| `بوتو3_ريساورسيس_اكتيون_كوستوم_موديليد_اكتيون` | `boto3.resources.action.CustomModeledAction` | دالة |
| `بوتو3_ريساورسيس_اكتيون_كوستوم_موديليد_اكتيون_ينجيكت` | `boto3.resources.action.CustomModeledAction.inject` | دالة |
| `بوتو3_ريساورسيس_اكتيون_ويتير_اكتيون` | `boto3.resources.action.WaiterAction` | دالة |
| `بوتو3_ريساورسيس_بارامس_إنشاء_ريكويست_باراميتيرس` | `boto3.resources.params.create_request_parameters` | دالة |
| `بوتو3_ريساورسيس_بارامس_بويلد_بارام_ستروكتور` | `boto3.resources.params.build_param_structure` | دالة |
| `بوتو3_ريساورسيس_بارامس_جلب_بيانات_ميمبير` | `boto3.resources.params.get_data_member` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_بويلد_يدينتيفيرس` | `boto3.resources.response.build_identifiers` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_بويلد_يمبتي_ريسبونس` | `boto3.resources.response.build_empty_response` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_راو_هاندلير` | `boto3.resources.response.RawHandler` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_ريساورك_هاندلير` | `boto3.resources.response.ResourceHandler` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_ريساورك_هاندلير_هاندل_ريسبونس_عنصر` | `boto3.resources.response.ResourceHandler.handle_response_item` | دالة |
| `بوتو3_ريساورسيس_ريسبونس_كل_نوت_لاشيء` | `boto3.resources.response.all_not_none` | دالة |
| `بوتو3_ريساورسيس_فاكتوري_ريساورك_فاكتوري` | `boto3.resources.factory.ResourceFactory` | دالة |
| `بوتو3_ريساورسيس_فاكتوري_ريساورك_فاكتوري_حمّل_فروم_ديفينيتيون` | `boto3.resources.factory.ResourceFactory.load_from_definition` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون` | `boto3.resources.collection.ResourceCollection` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون_باج_حجم` | `boto3.resources.collection.ResourceCollection.page_size` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون_باجيس` | `boto3.resources.collection.ResourceCollection.pages` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون_حد` | `boto3.resources.collection.ResourceCollection.limit` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون_صفّي` | `boto3.resources.collection.ResourceCollection.filter` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_ريساورك_كوليكتيون_كل` | `boto3.resources.collection.ResourceCollection.all` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_فاكتوري` | `boto3.resources.collection.CollectionFactory` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_فاكتوري_حمّل_فروم_ديفينيتيون` | `boto3.resources.collection.CollectionFactory.load_from_definition` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير` | `boto3.resources.collection.CollectionManager` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_باج_حجم` | `boto3.resources.collection.CollectionManager.page_size` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_باجيس` | `boto3.resources.collection.CollectionManager.pages` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_حد` | `boto3.resources.collection.CollectionManager.limit` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_صفّي` | `boto3.resources.collection.CollectionManager.filter` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_كل` | `boto3.resources.collection.CollectionManager.all` | دالة |
| `بوتو3_ريساورسيس_كوليكتيون_كوليكتيون_ماناجير_مكرر` | `boto3.resources.collection.CollectionManager.iterator` | دالة |
| `بوتو3_ريساورسيس_موديل_اكتيون` | `boto3.resources.model.Action` | دالة |
| `بوتو3_ريساورسيس_موديل_باراميتير` | `boto3.resources.model.Parameter` | دالة |
| `بوتو3_ريساورسيس_موديل_ديفينيتيون_ويث_بارامس` | `boto3.resources.model.DefinitionWithParams` | دالة |
| `بوتو3_ريساورسيس_موديل_ريساورك_موديل` | `boto3.resources.model.ResourceModel` | دالة |
| `بوتو3_ريساورسيس_موديل_ريساورك_موديل_جلب_اتريبوتيس` | `boto3.resources.model.ResourceModel.get_attributes` | دالة |
| `بوتو3_ريساورسيس_موديل_ريساورك_موديل_حمّل_رينام_طبّق` | `boto3.resources.model.ResourceModel.load_rename_map` | دالة |
| `بوتو3_ريساورسيس_موديل_ريسبونس_ريساورك` | `boto3.resources.model.ResponseResource` | دالة |
| `بوتو3_ريساورسيس_موديل_ريكويست` | `boto3.resources.model.Request` | دالة |
| `بوتو3_ريساورسيس_موديل_كوليكتيون` | `boto3.resources.model.Collection` | دالة |
| `بوتو3_ريساورسيس_موديل_ويتير` | `boto3.resources.model.Waiter` | دالة |
| `بوتو3_ريساورسيس_موديل_يدينتيفير` | `boto3.resources.model.Identifier` | دالة |
| `بوتو3_ريساورك` | `boto3.resource` | دالة |
| `بوتو3_س_3_ترانسفير_S_3_ترانسفير` | `boto3.s3.transfer.S3Transfer` | دالة |
| `بوتو3_س_3_ترانسفير_S_3_ترانسفير_دونلود_ملف` | `boto3.s3.transfer.S3Transfer.download_file` | دالة |
| `بوتو3_س_3_ترانسفير_S_3_ترانسفير_وبلود_ملف` | `boto3.s3.transfer.S3Transfer.upload_file` | دالة |
| `بوتو3_س_3_ترانسفير_إنشاء_ترانسفير_ماناجير` | `boto3.s3.transfer.create_transfer_manager` | دالة |
| `بوتو3_س_3_ترانسفير_بروجريس_رد_نداء_ينفوكير` | `boto3.s3.transfer.ProgressCallbackInvoker` | دالة |
| `بوتو3_س_3_ترانسفير_بروجريس_رد_نداء_ينفوكير_عند_بروجريس` | `boto3.s3.transfer.ProgressCallbackInvoker.on_progress` | دالة |
| `بوتو3_س_3_ترانسفير_ترانسفير_إعداد` | `boto3.s3.transfer.TransferConfig` | دالة |
| `بوتو3_س_3_ترانسفير_يملك_مينيموم_كرت_فيرسيون` | `boto3.s3.transfer.has_minimum_crt_version` | دالة |
| `بوتو3_س_3_ينجيكت_انسخ` | `boto3.s3.inject.copy` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_انسخ` | `boto3.s3.inject.bucket_copy` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_حمّل` | `boto3.s3.inject.bucket_load` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_دونلود_فيليوبج` | `boto3.s3.inject.bucket_download_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_دونلود_ملف` | `boto3.s3.inject.bucket_download_file` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_وبلود_فيليوبج` | `boto3.s3.inject.bucket_upload_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_بوكيت_وبلود_ملف` | `boto3.s3.inject.bucket_upload_file` | دالة |
| `بوتو3_س_3_ينجيكت_دونلود_فيليوبج` | `boto3.s3.inject.download_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_دونلود_ملف` | `boto3.s3.inject.download_file` | دالة |
| `بوتو3_س_3_ينجيكت_ديسابل_ثريدينج_يف_ألحق_نمط` | `boto3.s3.inject.disable_threading_if_append_mode` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_انسخ` | `boto3.s3.inject.object_copy` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_دونلود_فيليوبج` | `boto3.s3.inject.object_download_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_دونلود_ملف` | `boto3.s3.inject.object_download_file` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_سوماري_حمّل` | `boto3.s3.inject.object_summary_load` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_وبلود_فيليوبج` | `boto3.s3.inject.object_upload_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_وبجيكت_وبلود_ملف` | `boto3.s3.inject.object_upload_file` | دالة |
| `بوتو3_س_3_ينجيكت_وبلود_فيليوبج` | `boto3.s3.inject.upload_fileobj` | دالة |
| `بوتو3_س_3_ينجيكت_وبلود_ملف` | `boto3.s3.inject.upload_file` | دالة |
| `بوتو3_س_3_ينجيكت_ينجيكت_بوكيت_ميثودس` | `boto3.s3.inject.inject_bucket_methods` | دالة |
| `بوتو3_س_3_ينجيكت_ينجيكت_س_3_ترانسفير_ميثودس` | `boto3.s3.inject.inject_s3_transfer_methods` | دالة |
| `بوتو3_س_3_ينجيكت_ينجيكت_وبجيكت_سوماري_ميثودس` | `boto3.s3.inject.inject_object_summary_methods` | دالة |
| `بوتو3_س_3_ينجيكت_ينجيكت_وبجيكت_ميثودس` | `boto3.s3.inject.inject_object_methods` | دالة |
| `بوتو3_سيتوب_افتراضي_سيسيون` | `boto3.setup_default_session` | دالة |
| `بوتو3_سيسيون_سيسيون` | `boto3.session.Session` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_افيلابل_بارتيتيونس` | `boto3.session.Session.get_available_partitions` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_افيلابل_ريجيونس` | `boto3.session.Session.get_available_regions` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_افيلابل_ريساورسيس` | `boto3.session.Session.get_available_resources` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_افيلابل_سيرفيسيس` | `boto3.session.Session.get_available_services` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_قسّم_فور_ريجيون` | `boto3.session.Session.get_partition_for_region` | دالة |
| `بوتو3_سيسيون_سيسيون_جلب_كريدينتيالس` | `boto3.session.Session.get_credentials` | دالة |
| `بوتو3_سيسيون_سيسيون_ريساورك` | `boto3.session.Session.resource` | دالة |
| `بوتو3_سيسيون_سيسيون_كلينت` | `boto3.session.Session.client` | دالة |
| `بوتو3_ضبط_تدفق_لوجير` | `boto3.set_stream_logger` | دالة |
| `بوتو3_كلينت` | `boto3.client` | دالة |
| `بوتو3_كومبات_صفّي_بيثون_ديبريكاتيون_وارنينجس` | `boto3.compat.filter_python_deprecation_warnings` | دالة |
| `بوتو3_كومبات_يس_ألحق_نمط` | `boto3.compat.is_append_mode` | دالة |
| `بوتو3_وتيلس_سيرفيك_كونتيكست` | `boto3.utils.ServiceContext` | دالة |
| `بوتو3_وتيلس_كسول_استدعاء` | `boto3.utils.lazy_call` | دالة |
| `بوتو3_وتيلس_كسول_لوديد_ويتير_موديل` | `boto3.utils.LazyLoadedWaiterModel` | دالة |
| `بوتو3_وتيلس_كسول_لوديد_ويتير_موديل_جلب_ويتير` | `boto3.utils.LazyLoadedWaiterModel.get_waiter` | دالة |
| `بوتو3_وتيلس_ينجيكت_اتريبوت` | `boto3.utils.inject_attribute` | دالة |
| `بوتو3_يك_2_ديليتيتاجس_احذف_تاجس` | `boto3.ec2.deletetags.delete_tags` | دالة |
| `بوتو3_يك_2_ديليتيتاجس_ينجيكت_احذف_تاجس` | `boto3.ec2.deletetags.inject_delete_tags` | دالة |
| `بوتو3_يك_2_كريتيتاجس_إنشاء_تاجس` | `boto3.ec2.createtags.create_tags` | دالة |
| `بوتو3_يك_2_كريتيتاجس_ينجيكت_إنشاء_تاجس` | `boto3.ec2.createtags.inject_create_tags` | دالة |
| `بوتو3_يكسيبتيونس_S_3_ترانسفير_فيليد_خطأ` | `boto3.exceptions.S3TransferFailedError` | دالة |
| `بوتو3_يكسيبتيونس_S_3_وبلود_فيليد_خطأ` | `boto3.exceptions.S3UploadFailedError` | دالة |
| `بوتو3_يكسيبتيونس_بوتو_3_خطأ` | `boto3.exceptions.Boto3Error` | دالة |
| `بوتو3_يكسيبتيونس_بيثون_ديبريكاتيون_وارنينج` | `boto3.exceptions.PythonDeprecationWarning` | دالة |
| `بوتو3_يكسيبتيونس_دينامو_DB_نيدس_شرط_خطأ` | `boto3.exceptions.DynamoDBNeedsConditionError` | دالة |
| `بوتو3_يكسيبتيونس_دينامو_DB_نيدس_مفتاح_شرط_خطأ` | `boto3.exceptions.DynamoDBNeedsKeyConditionError` | دالة |
| `بوتو3_يكسيبتيونس_دينامو_DB_وبيراتيون_نوت_سوبورتيد_خطأ` | `boto3.exceptions.DynamoDBOperationNotSupportedError` | دالة |
| `بوتو3_يكسيبتيونس_ريتريس_يكسيديد_خطأ` | `boto3.exceptions.RetriesExceededError` | دالة |
| `بوتو3_يكسيبتيونس_ريساورك_حمّل_استثناء` | `boto3.exceptions.ResourceLoadException` | دالة |
| `بوتو3_يكسيبتيونس_ريساورك_نوت_يكسيستس_خطأ` | `boto3.exceptions.ResourceNotExistsError` | دالة |
| `بوتو3_يكسيبتيونس_نو_فيرسيون_فاوند` | `boto3.exceptions.NoVersionFound` | دالة |
| `بوتو3_يكسيبتيونس_ونكنون_API_فيرسيون_خطأ` | `boto3.exceptions.UnknownAPIVersionError` | دالة |
| `بوتو3_دوكس_اتر_ريساورك_شاب_دوكومينتير_EVENT_NAME` | `boto3.docs.attr.ResourceShapeDocumenter.EVENT_NAME` | ثابت |
| `بوتو3_دوكس_اكتيون_PUT_DATA_وارنينج_ميساج` | `boto3.docs.action.PUT_DATA_WARNING_MESSAGE` | ثابت |
| `بوتو3_دوكس_سيرفيك_سيرفيك_دوكومينتير_يكسامبل_PATH` | `boto3.docs.service.ServiceDocumenter.EXAMPLE_PATH` | ثابت |
| `بوتو3_دينامودب_أنواع_LIST` | `boto3.dynamodb.types.LIST` | ثابت |
| `بوتو3_دينامودب_أنواع_MAP` | `boto3.dynamodb.types.MAP` | ثابت |
| `بوتو3_دينامودب_أنواع_NULL` | `boto3.dynamodb.types.NULL` | ثابت |
| `بوتو3_دينامودب_أنواع_بولين` | `boto3.dynamodb.types.BOOLEAN` | ثابت |
| `بوتو3_دينامودب_أنواع_بيناري_2` | `boto3.dynamodb.types.BINARY` | ثابت |
| `بوتو3_دينامودب_أنواع_بيناري_SET` | `boto3.dynamodb.types.BINARY_SET` | ثابت |
| `بوتو3_دينامودب_أنواع_رقم` | `boto3.dynamodb.types.NUMBER` | ثابت |
| `بوتو3_دينامودب_أنواع_رقم_SET` | `boto3.dynamodb.types.NUMBER_SET` | ثابت |
| `بوتو3_دينامودب_أنواع_نص` | `boto3.dynamodb.types.STRING` | ثابت |
| `بوتو3_دينامودب_أنواع_نص_SET` | `boto3.dynamodb.types.STRING_SET` | ثابت |
| `بوتو3_ريساورسيس_موديل_ويتير_بريفيكس` | `boto3.resources.model.Waiter.PREFIX` | ثابت |
| `بوتو3_س_3_ترانسفير_HAS_CRT` | `boto3.s3.transfer.HAS_CRT` | ثابت |
| `بوتو3_س_3_ترانسفير_KB` | `boto3.s3.transfer.KB` | ثابت |
| `بوتو3_س_3_ترانسفير_MB` | `boto3.s3.transfer.MB` | ثابت |
| `بوتو3_س_3_كونستانتس_AUTO_ريسولف_ترانسفير_كلينت` | `boto3.s3.constants.AUTO_RESOLVE_TRANSFER_CLIENT` | ثابت |
| `بوتو3_س_3_كونستانتس_كلاسيك_ترانسفير_كلينت` | `boto3.s3.constants.CLASSIC_TRANSFER_CLIENT` | ثابت |
