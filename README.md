Last updated: 2026-12-05

# مكتبة python_minifier للغة APL

مكتبة python_minifier للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `python_minifier`.

## التثبيت

```
عمار مكتبة تحميل python_minifier
```

أو من داخل مشروعك:

```apl
استورد python_minifier
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `python_minifier`، فلازم تكون متسطبة:

```
pip install python_minifier
```

## الكلمات اللي بتضيفها

**275 عنصراً عربياً** (الدوال: 273، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيثون_مينيفير_است_انوتاتيون_أضف_بارينت` | `python_minifier.ast_annotation.add_parent` | دالة |
| `بيثون_مينيفير_است_انوتاتيون_جلب_بارينت` | `python_minifier.ast_annotation.get_parent` | دالة |
| `بيثون_مينيفير_است_انوتاتيون_ضبط_بارينت` | `python_minifier.ast_annotation.set_parent` | دالة |
| `بيثون_مينيفير_است_برينتير_برينت_است` | `python_minifier.ast_printer.print_ast` | دالة |
| `بيثون_مينيفير_است_برينتير_هل_ليتيرال` | `python_minifier.ast_printer.is_literal` | دالة |
| `بيثون_مينيفير_است_كومبات_بارام_سبيك` | `python_minifier.ast_compat.ParamSpec` | دالة |
| `بيثون_مينيفير_است_كومبات_تيمبلات_نص` | `python_minifier.ast_compat.TemplateStr` | دالة |
| `بيثون_مينيفير_است_كومبات_نوع_فار` | `python_minifier.ast_compat.TypeVar` | دالة |
| `بيثون_مينيفير_است_كومبات_نوع_فار_صف` | `python_minifier.ast_compat.TypeVarTuple` | دالة |
| `بيثون_مينيفير_است_كومبات_يكسيك` | `python_minifier.ast_compat.Exec` | دالة |
| `بيثون_مينيفير_است_كومبات_ينتيربولاتيون` | `python_minifier.ast_compat.Interpolation` | دالة |
| `بيثون_مينيفير_است_كومبار_كومبار_است` | `python_minifier.ast_compare.compare_ast` | دالة |
| `بيثون_مينيفير_است_كومبار_كومبار_خطأ` | `python_minifier.ast_compare.CompareError` | دالة |
| `بيثون_مينيفير_است_كومبار_كومبار_خطأ_ناميسباك` | `python_minifier.ast_compare.CompareError.namespace` | دالة |
| `بيثون_مينيفير_اوسلامبدا` | `python_minifier.awslambda` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص` | `python_minifier.t_string.TString` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص_راو_نص_فور` | `python_minifier.t_string.TString.raw_str_for` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص_كانديداتيس` | `python_minifier.t_string.TString.candidates` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص_كومبليت_ديبوج_سبيسيفير` | `python_minifier.t_string.TString.complete_debug_specifier` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص_نص_فور` | `python_minifier.t_string.TString.str_for` | دالة |
| `بيثون_مينيفير_ت_نص_T_نص_هل_كوريكت_است` | `python_minifier.t_string.TString.is_correct_ast` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة` | `python_minifier.t_string.InterpolationValue` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_جلب_كانديداتيس` | `python_minifier.t_string.InterpolationValue.get_candidates` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_فيسيت_تيمبلات_نص` | `python_minifier.t_string.InterpolationValue.visit_TemplateStr` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_فيسيت_جوينيد_نص` | `python_minifier.t_string.InterpolationValue.visit_JoinedStr` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_فيسيت_كونستانت` | `python_minifier.t_string.InterpolationValue.visit_Constant` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_فيسيت_لامبدا` | `python_minifier.t_string.InterpolationValue.visit_Lambda` | دالة |
| `بيثون_مينيفير_ت_نص_ينتيربولاتيون_قيمة_هل_كورلي` | `python_minifier.t_string.InterpolationValue.is_curly` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_استثناء_براكيتس_احذف_نو_ارج_استثناء_استدعاء` | `python_minifier.transforms.remove_exception_brackets.remove_no_arg_exception_call` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_اسيرتس_احذف_اسيرتس` | `python_minifier.transforms.remove_asserts.RemoveAsserts` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_اسيرتس_احذف_اسيرتس_سويت` | `python_minifier.transforms.remove_asserts.RemoveAsserts.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_احذف_انوتاتيونس` | `python_minifier.transforms.remove_annotations.RemoveAnnotations` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_احذف_انوتاتيونس_فيسيت_ارج` | `python_minifier.transforms.remove_annotations.RemoveAnnotations.visit_arg` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_احذف_انوتاتيونس_فيسيت_ارجومينتس` | `python_minifier.transforms.remove_annotations.RemoveAnnotations.visit_arguments` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_احذف_انوتاتيونس_فيسيت_ان_اسيجن` | `python_minifier.transforms.remove_annotations.RemoveAnnotations.visit_AnnAssign` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_احذف_انوتاتيونس_فيسيت_فونكتيون_ديف` | `python_minifier.transforms.remove_annotations.RemoveAnnotations.visit_FunctionDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_انوتاتيونس_خيارات_احذف_انوتاتيونس_خيارات` | `python_minifier.transforms.remove_annotations_options.RemoveAnnotationsOptions` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_باس_احذف_باس` | `python_minifier.transforms.remove_pass.RemovePass` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_باس_احذف_باس_سويت` | `python_minifier.transforms.remove_pass.RemovePass.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_بوسارجس_احذف_بوسارجس` | `python_minifier.transforms.remove_posargs.remove_posargs` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديبوج_احذف_ديبوج` | `python_minifier.transforms.remove_debug.RemoveDebug` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديبوج_احذف_ديبوج_فيسيت_يف` | `python_minifier.transforms.remove_debug.RemoveDebug.visit_If` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديبوج_احذف_ديبوج_كان_احذف` | `python_minifier.transforms.remove_debug.RemoveDebug.can_remove` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديبوج_احذف_ديبوج_كونستانت_قيمة` | `python_minifier.transforms.remove_debug.RemoveDebug.constant_value` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس_احذف_خطأ_برانتشيس` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches.remove_false_branches` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس_تشانجيس_سيمانتيكس` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches.changes_semantics` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس_جلب_ناميسباك_بروبيرتيس` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches.get_namespace_properties` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس_سويت` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_احذف_ديد_برانتشيس_كونستانت_تيست` | `python_minifier.transforms.remove_dead_branches.RemoveDeadBranches.constant_test` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_ناميسباك_بروبيرتيس` | `python_minifier.transforms.remove_dead_branches.NamespaceProperties` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ديد_برانتشيس_ين_فونكتيون_سكوب` | `python_minifier.transforms.remove_dead_branches.in_function_scope` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ليتيرال_ستاتيمينتس_احذف_ليتيرال_ستاتيمينتس` | `python_minifier.transforms.remove_literal_statements.RemoveLiteralStatements` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ليتيرال_ستاتيمينتس_احذف_ليتيرال_ستاتيمينتس_سويت` | `python_minifier.transforms.remove_literal_statements.RemoveLiteralStatements.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ليتيرال_ستاتيمينتس_احذف_ليتيرال_ستاتيمينتس_فيسيت_مودول` | `python_minifier.transforms.remove_literal_statements.RemoveLiteralStatements.visit_Module` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ليتيرال_ستاتيمينتس_احذف_ليتيرال_ستاتيمينتس_هل_ليتيرال_ستاتيمينت` | `python_minifier.transforms.remove_literal_statements.RemoveLiteralStatements.is_literal_statement` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_ليتيرال_ستاتيمينتس_جد_دوك` | `python_minifier.transforms.remove_literal_statements.find_doc` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_وبجيكت_أساس_احذف_وبجيكت` | `python_minifier.transforms.remove_object_base.RemoveObject` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_وبجيكت_أساس_احذف_وبجيكت_فيسيت_كلاس_ديف` | `python_minifier.transforms.remove_object_base.RemoveObject.visit_ClassDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_يكسبليسيت_ريتورن_لاشيء_احذف_يكسبليسيت_ريتورن_لاشيء` | `python_minifier.transforms.remove_explicit_return_none.RemoveExplicitReturnNone` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_يكسبليسيت_ريتورن_لاشيء_احذف_يكسبليسيت_ريتورن_لاشيء_فيسيت_ريتورن` | `python_minifier.transforms.remove_explicit_return_none.RemoveExplicitReturnNone.visit_Return` | دالة |
| `بيثون_مينيفير_ترانسفورمس_احذف_يكسبليسيت_ريتورن_لاشيء_احذف_يكسبليسيت_ريتورن_لاشيء_فيسيت_فونكتيون_ديف` | `python_minifier.transforms.remove_explicit_return_none.RemoveExplicitReturnNone.visit_FunctionDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير` | `python_minifier.transforms.suite_transformer.SuiteTransformer` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_أضف_تشيلد` | `python_minifier.transforms.suite_transformer.SuiteTransformer.add_child` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_جينيريك_فيسيت` | `python_minifier.transforms.suite_transformer.SuiteTransformer.generic_visit` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_سويت` | `python_minifier.transforms.suite_transformer.SuiteTransformer.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_اسينك_فور` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_AsyncFor` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_اسينك_فونكتيون_ديف` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_AsyncFunctionDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_اسينك_ويث` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_AsyncWith` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_تري` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_Try` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_تري_ستار` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_TryStar` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_تري_فينالي` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_TryFinally` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_تري_يكسيبت` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_TryExcept` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_طابق` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_Match` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_طابق_كاس` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_match_case` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_فور` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_For` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_فونكتيون_ديف` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_FunctionDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_كلاس_ديف` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_ClassDef` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_مودول` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_Module` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_وهيل` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_While` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_ويث` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_With` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_يف` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_If` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_سويت_ترانسفورمير_فيسيت_يكسيبت_هاندلير` | `python_minifier.transforms.suite_transformer.SuiteTransformer.visit_ExceptHandler` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_نود_فيسيتور` | `python_minifier.transforms.suite_transformer.NodeVisitor` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_نود_فيسيتور_جينيريك_فيسيت` | `python_minifier.transforms.suite_transformer.NodeVisitor.generic_visit` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_نود_فيسيتور_فيسيت` | `python_minifier.transforms.suite_transformer.NodeVisitor.visit` | دالة |
| `بيثون_مينيفير_ترانسفورمس_سويت_ترانسفورمير_نود_فيسيتور_فيسيت_كونستانت` | `python_minifier.transforms.suite_transformer.NodeVisitor.visit_Constant` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كومبين_يمبورتس_كومبين_يمبورتس` | `python_minifier.transforms.combine_imports.CombineImports` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كومبين_يمبورتس_كومبين_يمبورتس_سويت` | `python_minifier.transforms.combine_imports.CombineImports.suite` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كومبين_يمبورتس_يمبورت_كوارجس` | `python_minifier.transforms.combine_imports.import_kwargs` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_ساف_يفال` | `python_minifier.transforms.constant_folding.safe_eval` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس` | `python_minifier.transforms.constant_folding.FoldConstants` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس_فولد` | `python_minifier.transforms.constant_folding.FoldConstants.fold` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس_فيسيت_بين_وب` | `python_minifier.transforms.constant_folding.FoldConstants.visit_BinOp` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس_فيسيت_كومبار` | `python_minifier.transforms.constant_folding.FoldConstants.visit_Compare` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس_فيسيت_منطقي_وب` | `python_minifier.transforms.constant_folding.FoldConstants.visit_BoolOp` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_فولد_كونستانتس_فيسيت_وناري_وب` | `python_minifier.transforms.constant_folding.FoldConstants.visit_UnaryOp` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_هل_فولدابل_كونستانت` | `python_minifier.transforms.constant_folding.is_foldable_constant` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_ونبارس_يكسبريسيون` | `python_minifier.transforms.constant_folding.unparse_expression` | دالة |
| `بيثون_مينيفير_ترانسفورمس_كونستانت_فولدينج_يكوال_قيمة_اند_نوع` | `python_minifier.transforms.constant_folding.equal_value_and_type` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_أنواع` | `python_minifier.token_printer.TokenTypes` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير` | `python_minifier.token_printer.TokenPrinter` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_ألحق` | `python_minifier.token_printer.TokenPrinter.append` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_بيتيسليتيرال` | `python_minifier.token_printer.TokenPrinter.bytesliteral` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_تسترينج` | `python_minifier.token_printer.TokenPrinter.tstring` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_ديليميتير` | `python_minifier.token_printer.TokenPrinter.delimiter` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_سترينجليتيرال` | `python_minifier.token_printer.TokenPrinter.stringliteral` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_فسترينج` | `python_minifier.token_printer.TokenPrinter.fstring` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_فلوتنومبير` | `python_minifier.token_printer.TokenPrinter.floatnumber` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_كيورد` | `python_minifier.token_printer.TokenPrinter.keyword` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_ليف_بلوك` | `python_minifier.token_printer.TokenPrinter.leave_block` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_نهاية_ستاتيمينت` | `python_minifier.token_printer.TokenPrinter.end_statement` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_نيولين` | `python_minifier.token_printer.TokenPrinter.newline` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_وبيراتور` | `python_minifier.token_printer.TokenPrinter.operator` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_يدينتيفير` | `python_minifier.token_printer.TokenPrinter.identifier` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_يماجنومبير` | `python_minifier.token_printer.TokenPrinter.imagnumber` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_ينتيجير` | `python_minifier.token_printer.TokenPrinter.integer` | دالة |
| `بيثون_مينيفير_توكين_برينتير_توكين_برينتير_ينتير_بلوك` | `python_minifier.token_printer.TokenPrinter.enter_block` | دالة |
| `بيثون_مينيفير_توكين_برينتير_ديليميتير` | `python_minifier.token_printer.Delimiter` | دالة |
| `بيثون_مينيفير_توكين_برينتير_ديليميتير_جديد_عنصر` | `python_minifier.token_printer.Delimiter.new_item` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص` | `python_minifier.f_string.FString` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص_راو_نص_فور` | `python_minifier.f_string.FString.raw_str_for` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص_كانديداتيس` | `python_minifier.f_string.FString.candidates` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص_كومبليت_ديبوج_سبيسيفير` | `python_minifier.f_string.FString.complete_debug_specifier` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص_نص_فور` | `python_minifier.f_string.FString.str_for` | دالة |
| `بيثون_مينيفير_ف_نص_F_نص_هل_كوريكت_است` | `python_minifier.f_string.FString.is_correct_ast` | دالة |
| `بيثون_مينيفير_ف_نص_اوتير_F_نص` | `python_minifier.f_string.OuterFString` | دالة |
| `بيثون_مينيفير_ف_نص_اوتير_F_نص_نص_فور` | `python_minifier.f_string.OuterFString.str_for` | دالة |
| `بيثون_مينيفير_ف_نص_بايتات` | `python_minifier.f_string.Bytes` | دالة |
| `بيثون_مينيفير_ف_نص_فورمات_سبيك` | `python_minifier.f_string.FormatSpec` | دالة |
| `بيثون_مينيفير_ف_نص_فورمات_سبيك_كانديداتيس` | `python_minifier.f_string.FormatSpec.candidates` | دالة |
| `بيثون_مينيفير_ف_نص_فورمات_سبيك_نص_فور` | `python_minifier.f_string.FormatSpec.str_for` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة` | `python_minifier.f_string.FormattedValue` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_جلب_كانديداتيس` | `python_minifier.f_string.FormattedValue.get_candidates` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_فيسيت_بايتات` | `python_minifier.f_string.FormattedValue.visit_Bytes` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_فيسيت_جوينيد_نص` | `python_minifier.f_string.FormattedValue.visit_JoinedStr` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_فيسيت_لامبدا` | `python_minifier.f_string.FormattedValue.visit_Lambda` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_فيسيت_نص` | `python_minifier.f_string.FormattedValue.visit_Str` | دالة |
| `بيثون_مينيفير_ف_نص_فورماتيد_قيمة_هل_كورلي` | `python_minifier.f_string.FormattedValue.is_curly` | دالة |
| `بيثون_مينيفير_ف_نص_نص` | `python_minifier.f_string.Str` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير` | `python_minifier.module_printer.ModulePrinter` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_باتيرن` | `python_minifier.module_printer.ModulePrinter.pattern` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_احذف` | `python_minifier.module_printer.ModulePrinter.visit_Delete` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اسيجن` | `python_minifier.module_printer.ModulePrinter.visit_Assign` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اسيرت` | `python_minifier.module_printer.ModulePrinter.visit_Assert` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اسينك_فور` | `python_minifier.module_printer.ModulePrinter.visit_AsyncFor` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اسينك_فونكتيون_ديف` | `python_minifier.module_printer.ModulePrinter.visit_AsyncFunctionDef` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اسينك_ويث` | `python_minifier.module_printer.ModulePrinter.visit_AsyncWith` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_الياس` | `python_minifier.module_printer.ModulePrinter.visit_alias` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_ان_اسيجن` | `python_minifier.module_printer.ModulePrinter.visit_AnnAssign` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_اوج_اسيجن` | `python_minifier.module_printer.ModulePrinter.visit_AugAssign` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_بارام_سبيك` | `python_minifier.module_printer.ModulePrinter.visit_ParamSpec` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_باس` | `python_minifier.module_printer.ModulePrinter.visit_Pass` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_بريك` | `python_minifier.module_printer.ModulePrinter.visit_Break` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_برينت` | `python_minifier.module_printer.ModulePrinter.visit_Print` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_تري` | `python_minifier.module_printer.ModulePrinter.visit_Try` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_تري_ستار` | `python_minifier.module_printer.ModulePrinter.visit_TryStar` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_تري_فينالي` | `python_minifier.module_printer.ModulePrinter.visit_TryFinally` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_تري_يكسيبت` | `python_minifier.module_printer.ModulePrinter.visit_TryExcept` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_جلوبال` | `python_minifier.module_printer.ModulePrinter.visit_Global` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_ريتورن` | `python_minifier.module_printer.ModulePrinter.visit_Return` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_ريس` | `python_minifier.module_printer.ModulePrinter.visit_Raise` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق` | `python_minifier.module_printer.ModulePrinter.visit_Match` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_اس` | `python_minifier.module_printer.ModulePrinter.visit_MatchAs` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_تسلسل` | `python_minifier.module_printer.ModulePrinter.visit_MatchSequence` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_ستار` | `python_minifier.module_printer.ModulePrinter.visit_MatchStar` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_سينجليتون` | `python_minifier.module_printer.ModulePrinter.visit_MatchSingleton` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_قيمة` | `python_minifier.module_printer.ModulePrinter.visit_MatchValue` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_كاس` | `python_minifier.module_printer.ModulePrinter.visit_match_case` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_كلاس` | `python_minifier.module_printer.ModulePrinter.visit_MatchClass` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_مابينج` | `python_minifier.module_printer.ModulePrinter.visit_MatchMapping` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_طابق_ور` | `python_minifier.module_printer.ModulePrinter.visit_MatchOr` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_فور` | `python_minifier.module_printer.ModulePrinter.visit_For` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_فونكتيون_ديف` | `python_minifier.module_printer.ModulePrinter.visit_FunctionDef` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_كلاس_ديف` | `python_minifier.module_printer.ModulePrinter.visit_ClassDef` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_كونتينوي` | `python_minifier.module_printer.ModulePrinter.visit_Continue` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_مودول` | `python_minifier.module_printer.ModulePrinter.visit_Module` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_نوع_الياس` | `python_minifier.module_printer.ModulePrinter.visit_TypeAlias` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_نوع_فار` | `python_minifier.module_printer.ModulePrinter.visit_TypeVar` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_نوع_فار_صف` | `python_minifier.module_printer.ModulePrinter.visit_TypeVarTuple` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_نونلوكال` | `python_minifier.module_printer.ModulePrinter.visit_Nonlocal` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_وهيل` | `python_minifier.module_printer.ModulePrinter.visit_While` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_ويث` | `python_minifier.module_printer.ModulePrinter.visit_With` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_ويثيتيم` | `python_minifier.module_printer.ModulePrinter.visit_withitem` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يف` | `python_minifier.module_printer.ModulePrinter.visit_If` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يكسبر` | `python_minifier.module_printer.ModulePrinter.visit_Expr` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يكسيبت_هاندلير` | `python_minifier.module_printer.ModulePrinter.visit_ExceptHandler` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يكسيك` | `python_minifier.module_printer.ModulePrinter.visit_Exec` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يلد` | `python_minifier.module_printer.ModulePrinter.visit_Yield` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يلد_فروم` | `python_minifier.module_printer.ModulePrinter.visit_YieldFrom` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يمبورت` | `python_minifier.module_printer.ModulePrinter.visit_Import` | دالة |
| `بيثون_مينيفير_مودول_برينتير_مودول_برينتير_فيسيت_يمبورت_فروم` | `python_minifier.module_printer.ModulePrinter.visit_ImportFrom` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_بايتات` | `python_minifier.ministring.MiniBytes` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_بايتات_إلى_شورت` | `python_minifier.ministring.MiniBytes.to_short` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_بايتات_إلى_لونج` | `python_minifier.ministring.MiniBytes.to_long` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_نص` | `python_minifier.ministring.MiniString` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_نص_إلى_شورت` | `python_minifier.ministring.MiniString.to_short` | دالة |
| `بيثون_مينيفير_مينيسترينج_ميني_نص_إلى_لونج` | `python_minifier.ministring.MiniString.to_long` | دالة |
| `بيثون_مينيفير_مينيفي` | `python_minifier.minify` | دالة |
| `بيثون_مينيفير_وتيل_هل_كونستانت_نود` | `python_minifier.util.is_constant_node` | دالة |
| `بيثون_مينيفير_ونبارس` | `python_minifier.unparse` | دالة |
| `بيثون_مينيفير_ونستابل_مينيفيكاتيون` | `python_minifier.UnstableMinification` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير` | `python_minifier.expression_printer.ExpressionPrinter` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_بريسيدينك` | `python_minifier.expression_printer.ExpressionPrinter.precedence` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت` | `python_minifier.expression_printer.ExpressionPrinter.visit` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_L_شيفت` | `python_minifier.expression_printer.ExpressionPrinter.visit_LShift` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_R_شيفت` | `python_minifier.expression_printer.ExpressionPrinter.visit_RShift` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_U_أضف` | `python_minifier.expression_printer.ExpressionPrinter.visit_UAdd` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_U_سوب` | `python_minifier.expression_printer.ExpressionPrinter.visit_USub` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_أضف` | `python_minifier.expression_printer.ExpressionPrinter.visit_Add` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_اتريبوت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Attribute` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ارج` | `python_minifier.expression_printer.ExpressionPrinter.visit_arg` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ارجومينتس` | `python_minifier.expression_printer.ExpressionPrinter.visit_arguments` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_استدعاء` | `python_minifier.expression_printer.ExpressionPrinter.visit_Call` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_اسم` | `python_minifier.expression_printer.ExpressionPrinter.visit_Name` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_اسم_كونستانت` | `python_minifier.expression_printer.ExpressionPrinter.visit_NameConstant` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_اند` | `python_minifier.expression_printer.ExpressionPrinter.visit_And` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_اويت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Await` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بايتات` | `python_minifier.expression_printer.ExpressionPrinter.visit_Bytes` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بو` | `python_minifier.expression_printer.ExpressionPrinter.visit_Pow` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بيت_اند` | `python_minifier.expression_printer.ExpressionPrinter.visit_BitAnd` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بيت_كسور` | `python_minifier.expression_printer.ExpressionPrinter.visit_BitXor` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بيت_ور` | `python_minifier.expression_printer.ExpressionPrinter.visit_BitOr` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_بين_وب` | `python_minifier.expression_printer.ExpressionPrinter.visit_BinOp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_تيمبلات_نص` | `python_minifier.expression_printer.ExpressionPrinter.visit_TemplateStr` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_جت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Gt` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_جت_E` | `python_minifier.expression_printer.ExpressionPrinter.visit_GtE` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_جوينيد_نص` | `python_minifier.expression_printer.ExpressionPrinter.visit_JoinedStr` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_جينيراتور_يكسب` | `python_minifier.expression_printer.ExpressionPrinter.visit_GeneratorExp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ديف` | `python_minifier.expression_printer.ExpressionPrinter.visit_Div` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ريبر` | `python_minifier.expression_printer.ExpressionPrinter.visit_Repr` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ستاريد` | `python_minifier.expression_printer.ExpressionPrinter.visit_Starred` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_سوب` | `python_minifier.expression_printer.ExpressionPrinter.visit_Sub` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_سوبسكريبت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Subscript` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_شريحة` | `python_minifier.expression_printer.ExpressionPrinter.visit_Slice` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_صف` | `python_minifier.expression_printer.ExpressionPrinter.visit_Tuple` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ضبط` | `python_minifier.expression_printer.ExpressionPrinter.visit_Set` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ضبط_كومب` | `python_minifier.expression_printer.ExpressionPrinter.visit_SetComp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_فلور_ديف` | `python_minifier.expression_printer.ExpressionPrinter.visit_FloorDiv` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_فهرس` | `python_minifier.expression_printer.ExpressionPrinter.visit_Index` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_قائمة` | `python_minifier.expression_printer.ExpressionPrinter.visit_List` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_قائمة_كومب` | `python_minifier.expression_printer.ExpressionPrinter.visit_ListComp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_قاموس` | `python_minifier.expression_printer.ExpressionPrinter.visit_Dict` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_قاموس_كومب` | `python_minifier.expression_printer.ExpressionPrinter.visit_DictComp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_كومبار` | `python_minifier.expression_printer.ExpressionPrinter.visit_Compare` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_كومبريهينسيون` | `python_minifier.expression_printer.ExpressionPrinter.visit_comprehension` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_كونستانت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Constant` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_كيورد` | `python_minifier.expression_printer.ExpressionPrinter.visit_keyword` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_لامبدا` | `python_minifier.expression_printer.ExpressionPrinter.visit_Lambda` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_لت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Lt` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_لت_E` | `python_minifier.expression_printer.ExpressionPrinter.visit_LtE` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_مات_مولت` | `python_minifier.expression_printer.ExpressionPrinter.visit_MatMult` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_منطقي_وب` | `python_minifier.expression_printer.ExpressionPrinter.visit_BoolOp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_مود` | `python_minifier.expression_printer.ExpressionPrinter.visit_Mod` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_مولت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Mult` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ناميد_يكسبر` | `python_minifier.expression_printer.ExpressionPrinter.visit_NamedExpr` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_نص` | `python_minifier.expression_printer.ExpressionPrinter.visit_Str` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_نوت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Not` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_نوت_يق` | `python_minifier.expression_printer.ExpressionPrinter.visit_NotEq` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_نوت_ين` | `python_minifier.expression_printer.ExpressionPrinter.visit_NotIn` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_نوم` | `python_minifier.expression_printer.ExpressionPrinter.visit_Num` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_هل` | `python_minifier.expression_printer.ExpressionPrinter.visit_Is` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_هل_نوت` | `python_minifier.expression_printer.ExpressionPrinter.visit_IsNot` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ور` | `python_minifier.expression_printer.ExpressionPrinter.visit_Or` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_وناري_وب` | `python_minifier.expression_printer.ExpressionPrinter.visit_UnaryOp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ونكنون` | `python_minifier.expression_printer.ExpressionPrinter.visit_Unknown` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_يف_يكسب` | `python_minifier.expression_printer.ExpressionPrinter.visit_IfExp` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_يق` | `python_minifier.expression_printer.ExpressionPrinter.visit_Eq` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_يكسبريسيون` | `python_minifier.expression_printer.ExpressionPrinter.visit_Expression` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_يكست_شريحة` | `python_minifier.expression_printer.ExpressionPrinter.visit_ExtSlice` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_يليبسيس` | `python_minifier.expression_printer.ExpressionPrinter.visit_Ellipsis` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ين` | `python_minifier.expression_printer.ExpressionPrinter.visit_In` | دالة |
| `بيثون_مينيفير_يكسبريسيون_برينتير_يكسبريسيون_برينتير_فيسيت_ينفيرت` | `python_minifier.expression_printer.ExpressionPrinter.visit_Invert` | دالة |
| `بيثون_مينيفير_است_برينتير_يندينت` | `python_minifier.ast_printer.INDENT` | ثابت |
| `بيثون_مينيفير_مينيسترينج_باكسلاش` | `python_minifier.ministring.BACKSLASH` | ثابت |
