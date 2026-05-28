# 通用语言

模型充当着管理软件开发人员与领域专家之间沟通的通用语言。下表展示了通用语言及其等效伪代码的示例：

| **通用语言** | **等效伪代码** | **备注** |
| --- | --- | --- |
| 我们管理疫苗 | `AdministerVaccines {}` | 非核心领域——需要更具体的细节 |
| 我们为患者接种流感疫苗 | `patientNeedAFluShot()` | 更好，但可能缺少某些领域概念 |
| 护士按标准剂量为患者接种流感疫苗 | `Nurse->administer vaccine(patient, Vaccine.getStandardDose())` | 好得多，以此作为起点可能不错 |