# CT 판독 소견 텍스트 SR 생성

PACS 업로드 (C-STORE) → PACS Web Viewer

SR Viewer (RadiAnt / DCMTK(dsrdump) / Orthanc) 트리 표시 정상

Findings / Impression 분리

Image Reference + SCOORD 연결

### 1. header
```
#include "dcmtk/config/osconfig.h"
#include "dcmtk/dcmsr/dsrdoc.h"
#include "dcmtk/dcmsr/dsrtree.h"
#include "dcmtk/dcmsr/dsrimgvl.h"
#include "dcmtk/dcmsr/dsrscoord.h"
#include "dcmtk/dcmdata/dctk.h"
#include "dcmtk/dcmdata/dcuid.h"
```

### 2. create sr doc
```
     DSRDocument srDoc;
     srDoc.createNewDocument(DSRTypes::DT_BasicTextSR);
```

### 3. Patient/Study/Series/SOP metadata Configuration
```
    srDoc.setPatientName("DOE^JOHN");
    srDoc.setPatientID("123456");

    srDoc.setStudyInstanceUID("1.2.840.113619.2.55.3.604688435.20260105");
    srDoc.setSeriesInstanceUID("1.2.840.113619.2.55.3.604688435.20260105.1");
    srDoc.setSOPInstanceUID(DSRTypes::generateUID());

    srDoc.setModality("SR");
```

### 4. Build SR Content Tree
```
    DSRDocumentTree& tree = srDoc.getTree();
    tree.clear();

    // Root CONTAINER
    tree.addContentItem(
        DSRTypes::RT_isRoot,
        DSRTypes::VT_Container
    );

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("18748-4", "LN", "Diagnostic Imaging Report")
    );
```

### 5. Add Findings (TEXT)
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

### 6. Add Findings as TEXT Content Item
```
    tree.addContentItem(
        DSRTypes::RT_contains,
        DSRTypes::VT_Image
    );

    DSRImageReferenceValue imgRef;
    imgRef.setSOPClassUID(UID_CTImageStorage);
    imgRef.setSOPInstanceUID("1.2.840.113619.2.55.3.604688435.20260105.100");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121191", "DCM", "Referenced Image")
    );

    tree.getCurrentContentItem().setImageReference(imgRef);
```

### 7. Spatial Coordinate (SCOORD)
```
    tree.addContentItem(
        DSRTypes::RT_contains,
        DSRTypes::VT_SCoord
    );

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121231", "DCM", "Image Region")
    );

    DSRSCoordValue scoord(DSRTypes::GT_Polyline);
    scoord.addGraphicData(100, 120);
    scoord.addGraphicData(200, 220);

    tree.getCurrentContentItem().setSCoordValue(scoord);
```

### 8. Add Impression (TEXT)
```
    tree.goUp(); // back to root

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
    OFCondition status = srDoc.writeFile("CT_Report_SR.dcm");

    if (status.bad())
        return 1;

    return 0;
```


