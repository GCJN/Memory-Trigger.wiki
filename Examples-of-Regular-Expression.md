## How to Extract Time Representations with Regular Expressions
1. Preprocessing
2. Matching Regular Expression 
3. Apply Time information

### Preprocessing(전처리)


     <pre><code> Date date = new Date();
        SimpleDateFormat sdf = new SimpleDateFormat("yy:MM:dd:hh:mm:ss:a"); //현재 날짜
        String tempTime = sdf.format(date);
        String temp[] = tempTime.split(":");

        //현재 날짜를 초기화해준다.
        curYear = Integer.parseInt(temp[0]);
        curMonth = Integer.parseInt(temp[1]);
        curDay = Integer.parseInt(temp[2]);
        curHour = Integer.parseInt(temp[3]);
        curMinute = Integer.parseInt(temp[4]);
        //curSecond = Integer.parseInt(temp[5]);

        curA = temp[6];
        //calA = temp[6]; //오전을 기본값으로 두고 있었기에 에러가 났으므로 수정함.

        //24시간 기준으로 오전과 오후를 나눈다
        if (curA.equals("오전") && curHour == 12) {
            curHour = 0; //0시
        }

        if (curA.equals("오후") && curHour == 12) {
            curHour = 12;
        } else if (curA.equals("오후")) {
            curHour += 12;
        } </code></pre>
### Korean(한국어)
     * 


### English(영어)
     * on May 4 at 3:50 p.m


<pre><code>regex = "(january|february|march|april|may|june|july|august|september|october|november|december) ([1-3]?[0-9]) ([1]?[0-9]):([0-5]?[0-9]) (a.m.|p.m.|am|pm)";
if (checkExtract1(searchTarget, regex)) 
return true;</code></pre>
