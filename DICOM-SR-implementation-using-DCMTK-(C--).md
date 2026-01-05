# CT 판독 소견 텍스트 SR 생성

### 1. header
```
#include "dcmtk/dcmsr/dsrdoc.h"
#include "dcmtk/dcmsr/dsrtree.h"
#include "dcmtk/dcmdata/dctk.h"
```

### 2. create sr doc
```
DSRDocument srDoc;
srDoc.createNewDocument(DSRTypes::DT_BasicTextSR);
```

### 3. Patient metadata Configuration
```
srDoc.setPatientName("DOE^JOHN");
srDoc.setPatientID("123456");

srDoc.setStudyInstanceUID("1.2.840.113619.2.55.3.604688435.20260105");
srDoc.setSeriesInstanceUID("1.2.840.113619.2.55.3.604688435.20260105.1");
srDoc.setSOPInstanceUID(DSRTypes::generateUID());
```

### 4. SR Tree Construction
```
DSRDocumentTree& tree = srDoc.getTree();
tree.clear();

tree.addContentItem(
    DSRTypes::RT_isRoot,
    DSRTypes::VT_Container
);

tree.getCurrentContentItem().setConceptName(
    DSRCodedEntryValue("18748-4", "LN", "Diagnostic Imaging Report")
);
```

### 5. Add Interpretation Text
```
tree.addContentItem(
    DSRTypes::RT_contains,
    DSRTypes::VT_Text
);

tree.getCurrentContentItem().setConceptName(
    DSRCodedEntryValue("121070", "DCM", "Findings")
);

tree.getCurrentContentItem().setStringValue(
    "No evidence of intracranial hemorrhage."
);
```

### 6. Add Impression
```
tree.goUp();

tree.addContentItem(
    DSRTypes::RT_contains,
    DSRTypes::VT_Text
);

tree.getCurrentContentItem().setConceptName(
    DSRCodedEntryValue("121071", "DCM", "Impression")
);

tree.getCurrentContentItem().setStringValue(
    "Normal brain CT."
);
```

### 7. Save as file
```
srDoc.writeFile("CT_Report_SR.dcm");
```

PACS 업로드 혹은 DICOM SR viewe로 보기


