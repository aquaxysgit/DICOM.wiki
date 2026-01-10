```
#include "dcmtk/config/osconfig.h"  // DCMTK 기본 설정 (필수)
#include "dcmtk/dcmdata/dctk.h"     // DCMTK 데이터 처리
#include "dcmtk/dcmsr/dsrdoc.h"     // SR 문서 클래스
#include "dcmtk/dcmsr/dsrtree.h"    // SR 트리 구조
#include "dcmtk/dcmsr/dsrtypes.h"   // SR 타입 정의
#include "dcmtk/dcmsr/codes/dcm.h"  // DCM 코드 (Impression 등)
#include "dcmtk/dcmsr/codes/ln.h"   // LN 코드 (Diagnostic Imaging Report 등)
#include "dcmtk/dcmsr/codes/sct.h"  // SCT 코드 (Procedure 등, 추가 임포트)
#include "dcmtk/dcmjpeg/djdecode.h" // JPEG 디코딩 지원 (이미지 참조 시 필요할 수 있음)
#include "dcmtk/dcmimgle/dcmimage.h" // 이미지 처리 (옵션)
#include <iostream>                 // 표준 입출력
#include <string>                   // 문자열 처리
#include <vector>                   // 벡터 사용 (여러 참조 관리)

// 에러 핸들링 매크로 정의 (실무에서 편리)
#define CHECK_STATUS(status, msg) \
    if (status.bad()) { \
        std::cerr << "Error: " << msg << " - " << status.text() << std::endl; \
        return 1; \
    }

// UID 생성 헬퍼 함수 (실무에서 자주 사용)
std::string generateUniqueUID() {
    return DSRTypes::generateUID();
}

// 이미지 참조 리스트 (실무에서 여러 이미지 참조)
struct ImageReference {
    std::string sopClassUID;
    std::string sopInstanceUID;
    std::string seriesInstanceUID;  // 추가: 시리즈 UID
};

int main() {
    // DCMTK 초기화 (JPEG 등 압축 지원 등록, 실무 필수)
    DJDecoderRegistration::registerCodecs();

    // 1. SR Document 생성 (Basic Text SR 대신 Enhanced SR로 업그레이드, 더 실무적)
    DSRDocument srDoc;
    OFCondition status = srDoc.createNewDocument(DSRTypes::DT_EnhancedSR);
    CHECK_STATUS(status, "Creating Enhanced SR document");

    // 2. 환자 정보 설정 (더 상세하게 확장: 나이, 주소 등)
    srDoc.setPatientName("DOE^JOHN^^MR");  // 확장된 이름 형식
    srDoc.setPatientID("1234567890");      // 더 긴 ID
    srDoc.setPatientSex("M");
    srDoc.setPatientBirthDate("19800101");
    srDoc.setPatientAge("045Y");           // 나이 추가 (45세)
    srDoc.setPatientAddress("123 Main St, Anytown, USA");  // 주소 추가 (실무에서 환자 식별)

    // 3. 스터디/시리즈 정보 설정 (더 많은 메타데이터 추가)
    srDoc.setStudyDescription("Non-Contrast Brain CT for Headache Evaluation");
    srDoc.setStudyDate("20260106");        // 현재 날짜 기반
    srDoc.setStudyTime("140000");
    srDoc.setStudyInstanceUID(generateUniqueUID());
    srDoc.setSeriesDescription("Structured Report Series");
    srDoc.setSeriesInstanceUID(generateUniqueUID());
    srDoc.setSOPInstanceUID(generateUniqueUID());
    srDoc.setModality("SR");               // 모달리티 설정
    srDoc.setManufacturer("xAI Medical Systems");  // 제조사 추가 (커스텀)
    srDoc.setInstitutionName("xAI Hospital");     // 기관명 추가

    // Referring Physician 추가 (실무에서 필수: 의뢰 의사)
    srDoc.setReferringPhysicianName("SMITH^JANE^DR");

    // 4. SR 트리 구성 (더 복잡한 구조: History, Procedure, Findings, Impression, Recommendations)
    DSRDocumentTree& tree = srDoc.getTree();
    tree.clear();

    // Root CONTAINER 추가 (Diagnostic Imaging Report)
    status = tree.addContentItem(DSRTypes::RT_isRoot, DSRTypes::VT_Container);
    CHECK_STATUS(status, "Adding root container");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("18748-4", "LN", "Diagnostic Imaging Report")
    );
    tree.getCurrentContentItem().setContinuityOfContent(DSRTypes::COC_Separate);  // 콘텐츠 연속성 설정

    // 4.1 Patient History 섹션 추가 (새 섹션: 환자 병력)
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Container);
    CHECK_STATUS(status, "Adding History container");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121060", "DCM", "History")
    );

    // History 텍스트 추가
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding History text");
    tree.getCurrentContentItem().setStringValue(
        "Patient presents with severe headache for 2 days. No history of trauma. Previous CT normal in 2024."
    );

    // 4.2 Procedure 섹션 추가 (절차 설명)
    tree.goUp();  // 루트로 이동

    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Container);
    CHECK_STATUS(status, "Adding Procedure container");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("363679005", "SCT", "Imaging Procedure")  // SCT 코드 사용
    );

    // Procedure 코드 추가 (NUM 아이템으로 스캔 파라미터)
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Num);
    CHECK_STATUS(status, "Adding Procedure num");
    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("272741003", "SCT", "Slice Thickness")
    );
    tree.getCurrentContentItem().setNumericValue(DSRNumericMeasurementValue(5.0, "mm"));

    // Procedure 텍스트 추가
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding Procedure text");
    tree.getCurrentContentItem().setStringValue(
        "Non-contrast CT scan of the brain performed using standard protocol. 120 kVp, 200 mAs."
    );

    // 4.3 Findings 섹션 (판독 소견, 더 상세하게)
    tree.goUp();  // 루트로 이동

    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Container);
    CHECK_STATUS(status, "Adding Findings container");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121070", "DCM", "Findings")
    );

    // Findings 텍스트 아이템 1
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding Findings text 1");
    tree.getCurrentContentItem().setStringValue(
        "No evidence of intracranial hemorrhage or mass effect. Ventricles are normal in size and configuration."
    );

    // Findings 텍스트 아이템 2 (다중 아이템)
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding Findings text 2");
    tree.getCurrentContentItem().setStringValue(
        "Brain parenchyma shows no focal lesions. No midline shift observed."
    );

    // Findings에 NUM 아이템 추가 (측정값: 예, 뇌실 크기)
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Num);
    CHECK_STATUS(status, "Adding Findings num");
    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("G-D705", "SCT", "Ventricular Size")
    );
    tree.getCurrentContentItem().setNumericValue(DSRNumericMeasurementValue(10.5, "mm"));

    // 4.4 Image References 추가 (여러 이미지 참조, 실무에서 다중 슬라이스)
    std::vector<ImageReference> images = {
        {"1.2.840.10008.5.1.4.1.1.2", "1.2.840.113619.2.55.3.604688435.20260105.1.1", srDoc.getSeriesInstanceUID()},
        {"1.2.840.10008.5.1.4.1.1.2", "1.2.840.113619.2.55.3.604688435.20260105.1.2", srDoc.getSeriesInstanceUID()}
    };

    for (const auto& img : images) {
        DSRImageReferenceValue imgRef;
        imgRef.setSOPClassUID(img.sopClassUID.c_str());
        imgRef.setSOPInstanceUID(img.sopInstanceUID.c_str());
        imgRef.setSeriesInstanceUID(img.seriesInstanceUID.c_str());  // 추가 참조

        status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Image);
        CHECK_STATUS(status, "Adding image reference");
        tree.getCurrentContentItem().setImageReference(imgRef);
        tree.getCurrentContentItem().setConceptName(
            DSRCodedEntryValue("111028", "DCM", "Image Library")
        );
    }

    // 4.5 SCOORD 추가 (좌표 기반 병변, Findings 아래로 이동)
    tree.gotoNamedNode(DSRCodedEntryValue("121070", "DCM", "Findings"));

    // SCOORD 1: Polyline
    DSRGraphicDataList graphicData1;
    graphicData1.addItem(100, 120);
    graphicData1.addItem(200, 220);
    graphicData1.addItem(150, 180);  // 추가 포인트

    DSRSCoordValue scoord1(DSRTypes::GT_Polyline, graphicData1);

    status = tree.addContentItem(DSRTypes::RT_hasObsContext, DSRTypes::VT_SCoord);
    CHECK_STATUS(status, "Adding SCOORD 1");
    tree.getCurrentContentItem().setSCoordValue(scoord1);
    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("111010", "DCM", "Region of Interest")
    );

    // SCOORD 2: Circle (추가 예시)
    DSRGraphicDataList graphicData2;
    graphicData2.addItem(300, 400);  // 중심
    graphicData2.addItem(350, 400);  // 반지름 포인트

    DSRSCoordValue scoord2(DSRTypes::GT_Circle, graphicData2);

    status = tree.addContentItem(DSRTypes::RT_hasObsContext, DSRTypes::VT_SCoord);
    CHECK_STATUS(status, "Adding SCOORD 2");
    tree.getCurrentContentItem().setSCoordValue(scoord2);
    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("111041", "DCM", "Lesion Outline")
    );

    // 4.6 Impression 섹션
    tree.goUp();  // 루트로 이동

    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding Impression text");
    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121071", "DCM", "Impression")
    );
    tree.getCurrentContentItem().setStringValue(
        "Normal brain CT. No acute abnormalities. Recommend follow-up if symptoms persist."
    );

    // 4.7 Recommendations 섹션 추가 (새 섹션: 권고사항)
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Container);
    CHECK_STATUS(status, "Adding Recommendations container");

    tree.getCurrentContentItem().setConceptName(
        DSRCodedEntryValue("121072", "DCM", "Recommendations")
    );

    // Recommendations 텍스트
    status = tree.addContentItem(DSRTypes::RT_contains, DSRTypes::VT_Text);
    CHECK_STATUS(status, "Adding Recommendations text");
    tree.getCurrentContentItem().setStringValue(
        "Advise neurology consultation. Repeat CT in 6 months if needed."
    );

    // 5. 문서 완료 및 Verification (실무 필수: 판독 완료 플래그)
    srDoc.completeDocument();
    srDoc.setCompletionFlag(DSRTypes::CF_Complete);
    srDoc.setVerificationFlag(DSRTypes::VF_VerifiedFinal);

    // Verifier 추가 (판독 의사 서명)
    DSRVerifier verifier;
    verifier.setVerifierID("RAD001");
    verifier.setVerifierName("LEE^ALEX^DR");
    verifier.setVerificationDateTime("20260106150000");
    srDoc.addVerifier(verifier);

    // 6. 파일로 저장 (압축 옵션 추가)
    DcmFileFormat fileformat;
    status = srDoc.write(*fileformat.getDataset());
    CHECK_STATUS(status, "Writing to dataset");

    // 메타정보 추가 (실무: Specific Character Set)
    fileformat.getDataset()->putAndInsertString(DCM_SpecificCharacterSet, "ISO_IR 192");  // UTF-8 지원

    status = fileformat.saveFile("Advanced_CT_Report_SR.dcm", EXS_LittleEndianExplicit);
    CHECK_STATUS(status, "Saving SR file");

    std::cout << "Advanced DICOM SR file created successfully: Advanced_CT_Report_SR.dcm" << std::endl;

    // cleanup
    DJDecoderRegistration::cleanup();

    return 0;
}
```