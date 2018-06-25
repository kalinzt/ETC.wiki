//팝업닫기(쓰잘데기 없는 팝업 닫기)
  String winHandleBefore = driver.getWindowHandle();
  for(String winHandle : driver.getWindowHandles()){ driver.switchTo().window(winHandle); }
  driver.close();
  driver.switchTo().window(winHandleBefore);
