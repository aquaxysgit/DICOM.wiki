```
#include "dcmtk/config/osconfig.h"  // DCMTK 기본 설정 (필수, 운영 체제 관련 구성)
#include "dcmtk/dcmdata/dctk.h"     // DCMTK 데이터 처리 모듈 (DICOM 데이터 요소 처리)
#include "dcmtk/dcmsr/dsrdoc.h"     // SR 문서 클래스 (Structured Reporting 문서 관리)
#include "dcmtk/dcmsr/dsrtree.h"    // SR 트리 구조 (콘텐츠 아이템 트리 관리)
#include "dcmtk/dcmsr/dsrtypes.h"   // SR 타입 정의 (SR 관련 열거형 및 타입)
#include "dcmtk/dcmsr/codes/dcm.h"  // DCM 코드 (Impression 등 DICOM 코드셋)
#include "dcmtk/dcmsr/codes/ln.h"   // LN 코드 (Diagnostic Imaging Report 등 LOINC 코드)
#include "dcmtk/dcmsr/codes/sct.h"  // SCT 코드 (Procedure 등 SNOMED CT 코드)
#include "dcmtk/dcmsr/codes/srt.h"  // SRT 코드 (추가 코드셋 임포트, 실무에서 사용)
#include "dcmtk/dcmjpeg/djdecode.h" // JPEG 디코딩 지원 (이미지 참조 시 압축 처리)
#include "dcmtk/dcmjpeg/djencode.h" // JPEG 인코딩 지원 (추가, 실무에서 필요할 수 있음)
#include "dcmtk/dcmimgle/dcmimage.h" // 이미지 처리 (DICOM 이미지 로드/처리 옵션)
#include "dcmtk/dcmdata/dcpxitem.h"  // 픽셀 데이터 아이템 (이미지 참조 확장)
#include "dcmtk/oflog/oflog.h"      // DCMTK 로깅 모듈 (실무 디버깅용)
#include <iostream>                 // 표준 입출력 (콘솔 출력)
#include <string>                   // 문자열 처리 (UID, 이름 등)
#include <vector>                   // 벡터 사용 (여러 참조나 아이템 관리)
#include <map>                      // 맵 사용 (코드 매핑이나 설정 저장)
#include <fstream>                  // 파일 입출력 (로그 파일 등)
#include <ctime>                    // 시간 처리 (현재 날짜/시간 생성)
#include <iomanip>                  // 출력 형식화 (날짜 포맷)

// 에러 핸들링 매크로 정의 (실무에서 에러를 체계적으로 처리하기 위해 확장)
#define CHECK_STATUS(status, msg) \
    if (status.bad()) { \
        std::cerr << "Error: " << msg << " - " << status.text() << std::endl; \
        logError(msg + " - " + status.text()); \
        return 1; \
    }

// 로깅 함수 정의 (실무에서 로그 파일로 기록, 디버깅 용이)
void logInfo(const std::string& message) {
    std::ofstream logFile("sr_creation_log.txt", std::ios::app);
    if (logFile.is_open()) {
        time_t now = time(0);
        tm* ltm = localtime(&now);
        logFile << "[" << 1900 + ltm->tm_year << "-" 
                << std::setfill('0') << std::setw(2) << 1 + ltm->tm_mon << "-" 
                << std::setfill('0') << std::setw(2) << ltm->tm_mday << " "
                << std::setfill('0') << std::setw(2) << ltm->tm_hour << ":"
                << std::setfill('0') << std::setw(2) << ltm->tm_min << ":"
                << std::setfill('0') << std::setw(2) << ltm->tm_sec << "] INFO: " 
                << message << std::endl;
        logFile.close();
    }
}

void logError(const std::string& message) {
    std::ofstream logFile("sr_creation_log.txt", std::ios::app);
    if (logFile.is_open()) {
        time_t now = time(0);
        tm* ltm = localtime(&now);
        logFile << "[" << 1900 + ltm->tm_year << "-" 
                << std::setfill('0') << std::setw(2) << 1 + ltm->tm_mon << "-" 
                << std::setfill('0') << std::setw(2) << ltm->tm_mday << " "
                << std::setfill('0') << std::setw(2) << ltm->tm_hour << ":"
                << std::setfill('0') << std::setw(2) << ltm->tm_min << ":"
                << std::setfill('0') << std::setw(2) << ltm->tm_sec << "] ERROR: " 
                << message << std::endl;
        logFile.close();
    }
}

// UID 생성 헬퍼 함수 (실무에서 고유 UID를 안전하게 생성, 루트 UID 커스텀)
std::string generateUniqueUID(const std::string& root = "1.2.840.113619.2.55.3") {
    std::string uid = DSRTypes::generateUID();
    logInfo("Generated UID: " + uid);
    return root + "." + uid;  // 커스텀 루트 추가
}

// 이미지 참조 구조체 (실무에서 여러 속성 관리)
struct ImageReference {
    std::string sopClassUID;
    std::string sopInstanceUID;
    std::string seriesInstanceUID;
    std::string studyInstanceUID;  // 추가: 스터디 UID
    std::string frameOfReferenceUID;  // 추가: 참조 프레임 UID
};

// 코드 엔트리 매핑 (실무에서 자주 사용하는 코드 재사용)
std::map<std::string, DSRCodedEntryValue> codeMap = {
    {"DiagnosticReport", DSRCodedEntryValue("18748-4", "LN", "Diagnostic Imaging Report")},
    {"History", DSRCodedEntryValue("121060", "DCM", "History")},
    {"Procedure", DSRCodedEntryValue("363679005", "SCT", "Imaging Procedure")},
    {"Findings", DSRCodedEntryValue("121070", "DCM", "Findings")},
    {"Impression", DSRCodedEntryValue("121071", "DCM", "Impression")},
    {"Recommendations", DSRCodedEntryValue("121072", "DCM", "Recommendations")},
    {"Comparison", DSRCodedEntryValue("121074", "DCM", "Comparison to Previous Exam")},
    {"KeyImages", DSRCodedEntryValue("121180", "DCM", "Key Images")},
    {"Measurements", DSRCodedEntryValue("111030", "DCM", "Measurements")},
    {"Diagnosis", DSRCodedEntryValue("18782-3", "LN", "Radiology Diagnosis")},
    {"SliceThickness", DSRCodedEntryValue("272741003", "SCT", "Slice Thickness")},
    {"VentricularSize", DSRCodedEntryValue("G-D705", "SCT", "Ventricular Size")},
    {"RegionOfInterest", DSRCodedEntryValue("111010", "DCM", "Region of Interest")},
    {"LesionOutline", DSRCodedEntryValue("111041", "DCM", "Lesion Outline")},
    {"ImageLibrary", DSRCodedEntryValue("111028", "DCM", "Image Library")}
};

// 헬퍼 함수: 컨테이너 아이템 추가 (트리 구조 모듈화)
OFCondition addContainerItem(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, const DSRCodedEntryValue& concept, const std::string& logMsg) {
    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_Container);
    if (status.good()) {
        tree.getCurrentContentItem().setConceptName(concept);
        logInfo(logMsg + " added successfully.");
    }
    return status;
}

// 헬퍼 함수: 텍스트 아이템 추가
OFCondition addTextItem(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, const DSRCodedEntryValue& concept, const std::string& value, const std::string& logMsg) {
    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_Text);
    if (status.good()) {
        tree.getCurrentContentItem().setConceptName(concept);
        tree.getCurrentContentItem().setStringValue(value.c_str());
        logInfo(logMsg + " added with value: " + value);
    }
    return status;
}

// 헬퍼 함수: NUM 아이템 추가
OFCondition addNumItem(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, const DSRCodedEntryValue& concept, double value, const std::string& unit, const std::string& logMsg) {
    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_Num);
    if (status.good()) {
        tree.getCurrentContentItem().setConceptName(concept);
        tree.getCurrentContentItem().setNumericValue(DSRNumericMeasurementValue(value, unit.c_str()));
        logInfo(logMsg + " added with value: " + std::to_string(value) + " " + unit);
    }
    return status;
}

// 헬퍼 함수: 이미지 참조 추가
OFCondition addImageReference(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, const ImageReference& img, const DSRCodedEntryValue& concept, const std::string& logMsg) {
    DSRImageReferenceValue imgRef;
    imgRef.setSOPClassUID(img.sopClassUID.c_str());
    imgRef.setSOPInstanceUID(img.sopInstanceUID.c_str());
    imgRef.setSeriesInstanceUID(img.seriesInstanceUID.c_str());
    imgRef.setStudyInstanceUID(img.studyInstanceUID.c_str());
    imgRef.setFrameOfReferenceUID(img.frameOfReferenceUID.c_str());

    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_Image);
    if (status.good()) {
        tree.getCurrentContentItem().setImageReference(imgRef);
        tree.getCurrentContentItem().setConceptName(concept);
        logInfo(logMsg + " added for SOP Instance: " + img.sopInstanceUID);
    }
    return status;
}

// 헬퍼 함수: SCOORD 아이템 추가
OFCondition addSCoordItem(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, DSRTypes::E_GraphicType graphicType, const std::vector<std::pair<double, double>>& points, const DSRCodedEntryValue& concept, const std::string& logMsg) {
    DSRGraphicDataList graphicData;
    for (const auto& point : points) {
        graphicData.addItem(point.first, point.second);
    }

    DSRSCoordValue scoord(graphicType, graphicData);

    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_SCoord);
    if (status.good()) {
        tree.getCurrentContentItem().setSCoordValue(scoord);
        tree.getCurrentContentItem().setConceptName(concept);
        logInfo(logMsg + " added with " + std::to_string(points.size()) + " points.");
    }
    return status;
}

// 헬퍼 함수: CODE 아이템 추가 (진단 코드 등)
OFCondition addCodeItem(DSRDocumentTree& tree, DSRTypes::E_RelationshipType relType, const DSRCodedEntryValue& concept, const DSRCodedEntryValue& codeValue, const std::string& logMsg) {
    OFCondition status = tree.addContentItem(relType, DSRTypes::VT_Code);
    if (status.good()) {
        tree.getCurrentContentItem().setConceptName(concept);
        tree.getCurrentContentItem().setCodeValue(codeValue);
        logInfo(logMsg + " added with code: " + codeValue.getCodeValue().c_str());
    }
    return status;
}

// 메인 함수
int main() {
    // DCMTK 초기화 (JPEG 압축/디코딩 등록, 실무 필수)
    DJDecoderRegistration::registerCodecs();
    DJEncoderRegistration::registerCodecs();

    // 로깅 초기화 (로그 파일 클리어)
    std::ofstream logFile("sr_creation_log.txt", std::ios::trunc);
    logFile.close();
    logInfo("Starting DICOM SR creation process.");

    // 1. SR Document 생성 (Comprehensive SR로 업그레이드, 가장 포괄적)
    DSRDocument srDoc;
    OFCondition status = srDoc.createNewDocument(DSRTypes::DT_ComprehensiveSR);
    CHECK_STATUS(status, "Creating Comprehensive SR document");

    // 2. 환자 정보 설정 (매우 상세하게 확장: 인종, 직업, 연락처 등)
    srDoc.setPatientName("DOE^JOHN^^MR^^PHD");  // 확장된 이름 형식 (접두사, 접미사)
    srDoc.setPatientID("123456789012345");      // 더 긴 ID (실무 형식)
    srDoc.setPatientSex("M");
    srDoc.setPatientBirthDate("19800101");
    srDoc.setPatientAge("045Y");                // 나이 (연도 단위)
    srDoc.setPatientAddress("123 Main St, Anytown, CA 90210, USA");  // 전체 주소
    srDoc.setPatientTelephoneNumbers("555-123-4567");               // 전화번호 추가
    srDoc.setPatientEthnicGroup("Caucasian");                       // 인종 그룹
    srDoc.setPatientOccupation("Software Engineer");                // 직업
    srDoc.setPatientSmokingStatus("Non-smoker");                    // 흡연 상태
    srDoc.setPatientMedicalAlerts("Allergic to Penicillin");        // 의학적 경고
    logInfo("Patient information set.");

    // 3. 스터디/시리즈 정보 설정 (더 많은 메타데이터: Accession Number, Protocol 등)
    srDoc.setStudyDescription("Non-Contrast Brain CT for Chronic Headache and Neurological Evaluation");
    srDoc.setStudyDate("20260106");        // 스터디 날짜
    srDoc.setStudyTime("140000");          // 스터디 시간
    srDoc.setAccessionNumber("ACC123456"); // Accession Number 추가 (PACS 연동 필수)
    srDoc.setStudyInstanceUID(generateUniqueUID());
    srDoc.setSeriesDescription("Comprehensive Structured Report Series for Brain Imaging");
    srDoc.setSeriesInstanceUID(generateUniqueUID());
    srDoc.setSOPInstanceUID(generateUniqueUID());
    srDoc.setModality("SR");               // 모달리티
    srDoc.setManufacturer("xAI Advanced Medical Imaging Systems");  // 제조사 상세
    srDoc.setManufacturerModelName("NeuroScan Pro 5000");           // 모델명 추가
    srDoc.setInstitutionName("xAI International Hospital Network"); // 기관명
    srDoc.setInstitutionAddress("456 Health Blvd, MedCity, USA");   // 기관 주소
    srDoc.setInstitutionalDepartmentName("Radiology Department");   // 부서명

    // Referring Physician 추가 (다중 의사 가능, 여기서는 하나)
    srDoc.setReferringPhysicianName("SMITH^JANE^DR^^MD");
    srDoc.setReferringPhysicianTelephoneNumbers("555-987-6543");

    // 장비 정보 추가 (Equipment Module)
    srDoc.setDeviceSerialNumber("DEV-00123456");                    // 장비 시리얼
    srDoc.setSoftwareVersions("v2.5.1");                            // 소프트웨어 버전
    logInfo("Study and series information set.");

    // 4. SR 트리 구성 (매우 복잡한 구조: 더 많은 섹션 추가, 하위 컨테이너 다수)
    DSRDocumentTree& tree = srDoc.getTree();
    tree.clear();

    // Root CONTAINER 추가 (Diagnostic Imaging Report)
    status = addContainerItem(tree, DSRTypes::RT_isRoot, codeMap["DiagnosticReport"], "Root container");
    CHECK_STATUS(status, "Adding root container");
    tree.getCurrentContentItem().setContinuityOfContent(DSRTypes::COC_Separate);  // 분리된 콘텐츠
    tree.getCurrentContentItem().setTemplateIdentification(DSRTypes::TID_2000_BasicDiagnosticImagingReport);  // 템플릿 ID 추가 (실무 표준)

    // 4.1 Patient History 섹션 (환자 병력, 다중 텍스트 아이템)
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["History"], "Patient History container");
    CHECK_STATUS(status, "Adding History container");

    // History 텍스트 1: 현재 증상
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["History"], "Patient presents with severe headache for 2 days, accompanied by nausea and photophobia.", "History text 1");
    CHECK_STATUS(status, "Adding History text 1");

    // History 텍스트 2: 과거 병력
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["History"], "No history of trauma. Previous CT normal in 2024. Family history of migraines.", "History text 2");
    CHECK_STATUS(status, "Adding History text 2");

    // History 코드 아이템: 알레르기 코드
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["History"], DSRCodedEntryValue("91936005", "SCT", "Allergy to Penicillin"), "History code allergy");
    CHECK_STATUS(status, "Adding History code");

    // 4.2 Procedure 섹션 (절차 설명, NUM과 TEXT 혼합)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Procedure"], "Procedure container");
    CHECK_STATUS(status, "Adding Procedure container");

    // Procedure NUM 1: Slice Thickness
    status = addNumItem(tree, DSRTypes::RT_contains, codeMap["SliceThickness"], 5.0, "mm", "Procedure slice thickness");
    CHECK_STATUS(status, "Adding Procedure num 1");

    // Procedure NUM 2: kVp
    status = addNumItem(tree, DSRTypes::RT_contains, DSRCodedEntryValue("272740002", "SCT", "Tube Voltage"), 120.0, "kVp", "Procedure kVp");
    CHECK_STATUS(status, "Adding Procedure num 2");

    // Procedure NUM 3: mAs
    status = addNumItem(tree, DSRTypes::RT_contains, DSRCodedEntryValue("272742005", "SCT", "Tube Current"), 200.0, "mAs", "Procedure mAs");
    CHECK_STATUS(status, "Adding Procedure num 3");

    // Procedure 텍스트: 상세 설명
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Procedure"], "Non-contrast CT scan of the brain performed using standard axial protocol with helical acquisition.", "Procedure text");
    CHECK_STATUS(status, "Adding Procedure text");

    // Procedure 코드: 프로시저 타입
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Procedure"], DSRCodedEntryValue("103716009", "SCT", "CT of Head"), "Procedure code CT head");
    CHECK_STATUS(status, "Adding Procedure code");

    // 4.3 Comparison to Prior 섹션 추가 (이전 검사 비교, 새 섹션)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Comparison"], "Comparison container");
    CHECK_STATUS(status, "Adding Comparison container");

    // Comparison 텍스트 1
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Comparison"], "Compared to prior CT dated 2024-05-15: No interval change in brain parenchyma.", "Comparison text 1");
    CHECK_STATUS(status, "Adding Comparison text 1");

    // Comparison 텍스트 2
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Comparison"], "Ventricles unchanged in size. No new lesions identified.", "Comparison text 2");
    CHECK_STATUS(status, "Adding Comparison text 2");

    // 4.4 Findings 섹션 (판독 소견, 매우 상세: 다중 TEXT, NUM, CODE)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Findings"], "Findings container");
    CHECK_STATUS(status, "Adding Findings container");

    // Findings 텍스트 1: Intracranial
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Findings"], "No evidence of intracranial hemorrhage, infarction, or mass effect.", "Findings text 1");
    CHECK_STATUS(status, "Adding Findings text 1");

    // Findings 텍스트 2: Ventricles
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Findings"], "Ventricles are normal in size and configuration without hydrocephalus.", "Findings text 2");
    CHECK_STATUS(status, "Adding Findings text 2");

    // Findings 텍스트 3: Parenchyma
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Findings"], "Brain parenchyma shows no focal lesions or abnormal signal intensity.", "Findings text 3");
    CHECK_STATUS(status, "Adding Findings text 3");

    // Findings 텍스트 4: Midline
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Findings"], "No midline shift or herniation observed.", "Findings text 4");
    CHECK_STATUS(status, "Adding Findings text 4");

    // Findings NUM 1: Ventricular size
    status = addNumItem(tree, DSRTypes::RT_contains, codeMap["VentricularSize"], 10.5, "mm", "Findings ventricular size");
    CHECK_STATUS(status, "Adding Findings num 1");

    // Findings NUM 2: Additional measurement (e.g., Cistern size)
    status = addNumItem(tree, DSRTypes::RT_contains, DSRCodedEntryValue("G-D706", "SCT", "Cistern Size"), 8.2, "mm", "Findings cistern size");
    CHECK_STATUS(status, "Adding Findings num 2");

    // Findings CODE 1: Normal finding
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Findings"], DSRCodedEntryValue("373066001", "SCT", "Normal"), "Findings code normal");
    CHECK_STATUS(status, "Adding Findings code 1");

    // 4.5 Measurements 섹션 추가 (별도 컨테이너: 다중 측정값)
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Measurements"], "Measurements container");
    CHECK_STATUS(status, "Adding Measurements container");

    // Measurements NUM 1: Brain volume (예시)
    status = addNumItem(tree, DSRTypes::RT_contains, DSRCodedEntryValue("250104006", "SCT", "Brain Volume"), 1350.0, "cm3", "Measurements brain volume");
    CHECK_STATUS(status, "Adding Measurements num 1");

    // Measurements NUM 2: Gray matter thickness
    status = addNumItem(tree, DSRTypes::RT_contains, DSRCodedEntryValue("250105007", "SCT", "Gray Matter Thickness"), 2.8, "mm", "Measurements gray matter");
    CHECK_STATUS(status, "Adding Measurements num 2");

    // Measurements CODE: Measurement method
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Measurements"], DSRCodedEntryValue("10370003", "SCT", "Volumetric Analysis"), "Measurements method code");
    CHECK_STATUS(status, "Adding Measurements code");

    tree.goUp();  // Findings로 돌아감

    // 4.6 Key Images 섹션 추가 (키 이미지 참조, 새 섹션)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["KeyImages"], "Key Images container");
    CHECK_STATUS(status, "Adding Key Images container");

    // Key Images 이미지 참조 리스트 (다중)
    std::vector<ImageReference> keyImages = {
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()},
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()},
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()}
    };

    for (const auto& img : keyImages) {
        status = addImageReference(tree, DSRTypes::RT_contains, img, codeMap["KeyImages"], "Key Image reference");
        CHECK_STATUS(status, "Adding key image reference");
    }

    // 4.7 Image Library 섹션 (전체 이미지 참조, 다중)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["ImageLibrary"], "Image Library container");
    CHECK_STATUS(status, "Adding Image Library container");

    std::vector<ImageReference> images = {
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()},
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()},
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()},
        {"1.2.840.10008.5.1.4.1.1.2", generateUniqueUID(), srDoc.getSeriesInstanceUID(), srDoc.getStudyInstanceUID(), generateUniqueUID()}
    };

    for (const auto& img : images) {
        status = addImageReference(tree, DSRTypes::RT_contains, img, codeMap["ImageLibrary"], "Image Library reference");
        CHECK_STATUS(status, "Adding image library reference");
    }

    // 4.8 SCOORD 추가 (Findings 아래로 이동, 다중 SCOORD)
    tree.gotoNamedNode(codeMap["Findings"]);

    // SCOORD 1: Polyline for ROI
    std::vector<std::pair<double, double>> points1 = {{100, 120}, {200, 220}, {150, 180}, {180, 140}};
    status = addSCoordItem(tree, DSRTypes::RT_hasObsContext, DSRTypes::GT_Polyline, points1, codeMap["RegionOfInterest"], "SCOORD Polyline 1");
    CHECK_STATUS(status, "Adding SCOORD 1");

    // SCOORD 2: Circle for Lesion
    std::vector<std::pair<double, double>> points2 = {{300, 400}, {350, 400}};
    status = addSCoordItem(tree, DSRTypes::RT_hasObsContext, DSRTypes::GT_Circle, points2, codeMap["LesionOutline"], "SCOORD Circle 2");
    CHECK_STATUS(status, "Adding SCOORD 2");

    // SCOORD 3: Point for Annotation
    std::vector<std::pair<double, double>> points3 = {{500, 600}};
    status = addSCoordItem(tree, DSRTypes::RT_hasObsContext, DSRTypes::GT_Point, points3, DSRCodedEntryValue("111011", "DCM", "Annotation Point"), "SCOORD Point 3");
    CHECK_STATUS(status, "Adding SCOORD 3");

    // SCOORD 4: Ellipse 추가
    std::vector<std::pair<double, double>> points4 = {{400, 500}, {450, 500}, {400, 550}, {400, 450}};
    status = addSCoordItem(tree, DSRTypes::RT_hasObsContext, DSRTypes::GT_Ellipse, points4, DSRCodedEntryValue("111012", "DCM", "Ellipse ROI"), "SCOORD Ellipse 4");
    CHECK_STATUS(status, "Adding SCOORD 4");

    // 4.9 Impression 섹션 (인상, TEXT + CODE)
    tree.goUp();  // 루트로 이동
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Impression"], "Normal brain CT. No acute abnormalities detected. Mild age-related changes noted.", "Impression text");
    CHECK_STATUS(status, "Adding Impression text");

    // Impression CODE: Overall assessment
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Impression"], DSRCodedEntryValue("282291009", "SCT", "Normal Study"), "Impression code normal");
    CHECK_STATUS(status, "Adding Impression code");

    // 4.10 Recommendations 섹션 (권고사항, 다중 TEXT)
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Recommendations"], "Recommendations container");
    CHECK_STATUS(status, "Adding Recommendations container");

    // Recommendations 텍스트 1
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Recommendations"], "Advise neurology consultation for further evaluation of headaches.", "Recommendations text 1");
    CHECK_STATUS(status, "Adding Recommendations text 1");

    // Recommendations 텍스트 2
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Recommendations"], "Repeat CT in 6 months if symptoms persist or worsen.", "Recommendations text 2");
    CHECK_STATUS(status, "Adding Recommendations text 2");

    // Recommendations CODE: Follow-up type
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Recommendations"], DSRCodedEntryValue("309304001", "SCT", "Follow-up Recommended"), "Recommendations code");
    CHECK_STATUS(status, "Adding Recommendations code");

    // 4.11 Diagnosis 섹션 추가 (진단, CODE 중심)
    tree.goUp();  // 루트로 이동
    status = addContainerItem(tree, DSRTypes::RT_contains, codeMap["Diagnosis"], "Diagnosis container");
    CHECK_STATUS(status, "Adding Diagnosis container");

    // Diagnosis CODE 1: Primary diagnosis
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Diagnosis"], DSRCodedEntryValue("160245001", "SCT", "No Significant Abnormality"), "Diagnosis code 1");
    CHECK_STATUS(status, "Adding Diagnosis code 1");

    // Diagnosis CODE 2: Secondary
    status = addCodeItem(tree, DSRTypes::RT_contains, codeMap["Diagnosis"], DSRCodedEntryValue("386053000", "SCT", "Evaluation Procedure"), "Diagnosis code 2");
    CHECK_STATUS(status, "Adding Diagnosis code 2");

    // Diagnosis 텍스트: Summary
    status = addTextItem(tree, DSRTypes::RT_contains, codeMap["Diagnosis"], "Overall, the study is within normal limits for patient's age.", "Diagnosis text");
    CHECK_STATUS(status, "Adding Diagnosis text");

    // 5. 문서 완료 및 Verification (다중 Verifier, 실무 필수)
    srDoc.completeDocument();
    srDoc.setCompletionFlag(DSRTypes::CF_Complete);
    srDoc.setVerificationFlag(DSRTypes::VF_VerifiedFinal);

    // Verifier 1: Primary radiologist
    DSRVerifier verifier1;
    verifier1.setVerifierID("RAD001");
    verifier1.setVerifierName("LEE^ALEX^DR^^MD");
    verifier1.setVerificationDateTime("20260106150000");
    srDoc.addVerifier(verifier1);

    // Verifier 2: Secondary reviewer
    DSRVerifier verifier2;
    verifier2.setVerifierID("RAD002");
    verifier2.setVerifierName("KIM^SARA^DR^^PHD");
    verifier2.setVerificationDateTime("20260106153000");
    srDoc.addVerifier(verifier2);

    logInfo("Document completed and verified.");

    // 6. 파일로 저장 (압축 옵션, 메타정보 추가)
    DcmFileFormat fileformat;
    status = srDoc.write(*fileformat.getDataset());
    CHECK_STATUS(status, "Writing to dataset");

    // 추가 메타데이터: Specific Character Set (UTF-8 지원)
    fileformat.getDataset()->putAndInsertString(DCM_SpecificCharacterSet, "ISO_IR 192");

    // 추가: Content Date/Time
    fileformat.getDataset()->putAndInsertString(DCM_ContentDate, "20260106");
    fileformat.getDataset()->putAndInsertString(DCM_ContentTime, "150000");

    // 추가: Language of Content
    DcmCodeString language("en^US");
    fileformat.getDataset()->insert(new DcmCodeString(DCM_LanguageOfContentItemAndDescendants, language));

    status = fileformat.saveFile("Ultra_Advanced_CT_Report_SR.dcm", EXS_LittleEndianExplicit, EET_ExplicitLength, EGL_recalcGL);
    CHECK_STATUS(status, "Saving SR file");

    std::cout << "Ultra Advanced DICOM SR file created successfully: Ultra_Advanced_CT_Report_SR.dcm" << std::endl;
    logInfo("SR file saved successfully.");

    // cleanup (DCMTK 리소스 해제)
    DJDecoderRegistration::cleanup();
    DJEncoderRegistration::cleanup();

    return 0;
}
```