import React, { useState } from 'react';

// 메인 애플리케이션 컴포넌트
function App() {
  // URL 입력을 관리하는 상태 변수
  const [url, setUrl] = useState('');
  // 오류 메시지를 관리하는 상태 변수
  const [errorMessage, setErrorMessage] = useState('');

  // 미리 정의된 회사 링크 목록
  const companyLinks = [
    { name: '한영넉스 (HYNUX)', url: 'https://www.hynux.co.kr/', colorClass: 'from-teal-500 to-emerald-600' },
    { name: '세기비즈 (SegiBiz)', url: 'https://segibiz7.cafe24.com/', colorClass: 'from-blue-500 to-cyan-600' },
    { name: 'LS 산전 (LS Electric)', url: 'https://www.ls-electric.com/ko/', colorClass: 'from-red-500 to-rose-600' },
    { name: '오토닉스 (Autonics)', url: 'https://www.autonics.com/kr/main', colorClass: 'from-orange-500 to-amber-600' },
    { name: '파나소닉 (Panasonic)', url: 'https://industry.panasonic.com/kr/ko/renewal', colorClass: 'from-yellow-500 to-lime-600' },
    { name: '카콘 (Kacon)', url: 'https://www.kacon.co.kr/korean/', colorClass: 'from-green-500 to-emerald-600' },
    { name: '운영 (노이즈필터)', url: 'https://woonyoung.com/page/s0201_s3.php?n_media=27758&n_query=%EC%9A%B4%EC%98%81%EB%85%B8%EC%9D%B4%EC%A6%88%ED%95%84%ED%84%B0&n_rank=1&n_ad_group=grp-a001-01-000000050439514&n_ad=nad-a001-01-000000383221041&n_keyword_id=nkw-a001-01-000007150065374&n_keyword=%EC%9A%B4%EC%98%81%EB%85%B8%EC%9D%B4%EC%A6%88%ED%95%84%ED%84%B0&n_campaign_type=1&n_ad_group_type=1&n_match=1', colorClass: 'from-purple-500 to-fuchsia-600' },
  ];

  // URL 열기 함수 (재사용 가능하도록 별도로 분리)
  const openExternalUrl = (targetUrl) => {
    try {
      // 새 탭에서 URL 열기
      window.open(targetUrl, '_blank');
      setErrorMessage(''); // 성공 시 오류 메시지 초기화
    } catch (error) {
      // URL 열기 실패 시 오류 메시지 설정
      setErrorMessage('링크를 열 수 없습니다. 올바른 URL인지 확인해 주세요.');
      console.error('Failed to open URL:', error);
    }
  };

  // URL 열기 버튼 클릭 핸들러 (사용자 입력 URL)
  const handleOpenUrlFromInput = () => {
    // 입력된 URL이 비어 있는지 확인
    if (!url.trim()) {
      setErrorMessage('URL을 입력해 주세요.'); // URL이 없으면 오류 메시지 설정
      return;
    }

    // URL 유효성 검사 (간단한 http/https 프로토콜 검사)
    // 실제 사용 시 더 견고한 유효성 검사가 필요할 수 있습니다.
    const validUrl = url.startsWith('http://') || url.startsWith('https://') ? url : `https://${url}`;
    openExternalUrl(validUrl);
  };

  return (
    // 전체 컨테이너: 화면 중앙에 배치하고 배경색, 그림자, 둥근 모서리 적용
    <div className="min-h-screen bg-gradient-to-br from-purple-100 to-indigo-100 flex items-center justify-center p-4 font-sans">
      <div className="bg-white p-8 rounded-2xl shadow-xl border border-gray-200 w-full max-w-md">
        <h1 className="text-3xl font-extrabold text-gray-800 mb-6 text-center">
          🔗 링크 열기 프로그램
        </h1>

        {/* 미리 정의된 회사 링크 버튼 목록 */}
        <div className="space-y-3 mb-6">
          {companyLinks.map((link, index) => (
            <button
              key={index}
              onClick={() => openExternalUrl(link.url)}
              className={`w-full bg-gradient-to-r ${link.colorClass} text-white font-bold py-3 px-4 rounded-lg shadow-md hover:${link.colorClass.replace('from-', 'from-').replace('to-', 'to-')} focus:outline-none focus:ring-2 focus:ring-${link.colorClass.split('-')[1]}-500 focus:ring-opacity-75 transition duration-200 ease-in-out transform hover:scale-105`}
            >
              🚀 {link.name} 바로가기
            </button>
          ))}
        </div>

        {/* 구분선 */}
        <div className="relative flex py-5 items-center">
          <div className="flex-grow border-t border-gray-300"></div>
          <span className="flex-shrink mx-4 text-gray-500">또는 다른 링크 열기</span>
          <div className="flex-grow border-t border-gray-300"></div>
        </div>

        {/* URL 입력 필드 */}
        <div className="mb-4">
          <label htmlFor="url-input" className="block text-gray-700 text-sm font-medium mb-2">
            웹사이트 주소 입력:
          </label>
          <input
            id="url-input"
            type="text"
            className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-500 focus:border-transparent text-gray-800 placeholder-gray-400"
            placeholder="예: https://www.google.com 또는 google.com"
            value={url}
            onChange={(e) => {
              setUrl(e.target.value);
              setErrorMessage(''); // 입력 시 오류 메시지 초기화
            }}
            onKeyPress={(e) => {
              // 엔터 키를 누르면 URL 열기 함수 호출
              if (e.key === 'Enter') {
                handleOpenUrlFromInput();
              }
            }}
          />
        </div>

        {/* 오류 메시지 표시 영역 */}
        {errorMessage && (
          <div className="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded relative mb-4" role="alert">
            <span className="block sm:inline">{errorMessage}</span>
          </div>
        )}

        {/* URL 열기 버튼 (사용자 입력 URL) */}
        <button
          onClick={handleOpenUrlFromInput}
          className="w-full bg-gradient-to-r from-purple-600 to-indigo-600 text-white font-bold py-3 px-4 rounded-lg shadow-md hover:from-purple-700 hover:to-indigo-700 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:ring-opacity-75 transition duration-200 ease-in-out transform hover:scale-105"
        >
          입력된 링크 열기
        </button>

        {/* 설명 텍스트 */}
        <p className="text-sm text-gray-500 mt-6 text-center">
          위에 미리 정의된 버튼을 클릭하거나, 직접 웹사이트 주소를 입력하고 '입력된 링크 열기' 버튼을 클릭하세요.
        </p>
      </div>
    </div>
  );
}

export default App;
