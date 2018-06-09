## How to Extract Time Representations with Regular Expressions
> 1. Preprocessing
> 2. Matching Regular Expression 
> 3. Apply Time information

### 1. Preprocessing(전처리)
> Gets the current time information through Date Class.<br/>
> Time Simple Format is 'yy:MM:dd:hh:mm:ss:a'.<br/>
> Initialize 6 variables. (Year, Month, Day, Hour, Minute, Second, AM/PM)

<pre><code>Date date = new Date();
SimpleDateFormat sdf = new SimpleDateFormat("yy:MM:dd:hh:mm:ss:a");
String tempTime = sdf.format(date);
String temp[] = tempTime.split(":");

//Initialize Current Date
curYear = Integer.parseInt(temp[0]);
curMonth = Integer.parseInt(temp[1]);
curDay = Integer.parseInt(temp[2]);
curHour = Integer.parseInt(temp[3]);
curMinute = Integer.parseInt(temp[4]);
curSecond = Integer.parseInt(temp[5]);

curA = temp[6]; //AM,PM

//24 hours
if (curA.equals("오전") && curHour == 12) {
    curHour = 0;
}

if (curA.equals("오후") && curHour == 12) {
    curHour = 12;
} else if (curA.equals("오후")) {
    curHour += 12;
}</code></pre>

### 2. Matching Regular Expression
> ? - Words with more than 0<br/>
> [0-9] - 0 ~ 9<br/>
> | - OR

>### Korean(한국어)
     Ex) 5월 4일 오후 3시 50분

<pre><cod>regex = "regex = "(1?[0-9]) ?월 ?([1-3]?[0-9]) ?일 ?(오 ?전|오 ?후)? ?([1-2]?[0-9]) ?시 ?([1-5]?[0-9]) ?분";
if (checkExtract1(searchTarget, regex)) return true;</code></pre>


>### English(영어)
     Ex) on May 4 at 3:50 p.m

<pre><code>regex = "(january|february|march|april|may|june|july|august|september|october|november|december) ([1-3]?[0-9]) ([1]?[0-9]):([0-5]?[0-9]) (a.m.|p.m.|am|pm)";
if (checkExtract1(searchTarget, regex)) return true;</code></pre>

### 3. Apply Time Information
> **checkExtract1()** - If the time expression extracted from the voice contains information for " month " and " day " in order, this method extracts the time expression and assigns it to the set time value.<br/>
> **atTime()** - This method is not affected by the current time and applies the computation of the time expression of the extracted time if it is determined. ex) 오후 4시, 4 pm<br/>
> **compareMonth()** - Determine if it is this year or next year.<br/>
> **changeDate()** - Changed Calculated Date.<br/>

>### Korean(한국어)
<pre><code>public boolean checkExtract1(String searchTarget, String regex) {        
        Pattern pattern = Pattern.compile(regex);
        Matcher matcher = pattern.matcher(searchTarget);

        boolean isExtracted = false;
        String result = "";
        String[] temp = new String[4];
        while (matcher.find()) {
            System.out.println("extract24");

            isNextDay = true;
            isExtracted = true;

            result = matcher.group(0);
            result = result.replaceAll("오전", "");
            result = result.replaceAll("오후", "");
            temp = result.replaceAll(" ", "").split("월|일|시|분");

            // 시간표현 초기화
            calMonth = Integer.parseInt(temp[0]);
            calDay = Integer.parseInt(temp[1]);
            calHour = Integer.parseInt(temp[2]);
            calMinute = Integer.parseInt(temp[3]);

            //시간바꿔주기 위한것
            regex = "오전|오후";
            extract101(searchTarget, regex);

            if (curMonth * 43200 + curDay * 1440 + curHour * 60 + curMinute >= calMonth * 43200 + calDay * 1440 + calHour * 60 + calMinute)
                atTime(curYear + 1, Integer.parseInt(temp[0]), Integer.parseInt(temp[1]), Integer.parseInt(temp[2]), Integer.parseInt(temp[3]));
            else
                atTime(curYear, Integer.parseInt(temp[0]), Integer.parseInt(temp[1]), Integer.parseInt(temp[2]), Integer.parseInt(temp[3]));
        }
        return isExtracted;
    }


public void atTime(int y, int M, int d, int h, int m) {

        calYear = y;
        calMonth = M;
        calDay = d;
        calHour = h;
        calMinute = m;

        if (calHour >= 12) calA = "오후";
    }</code></pre>

>### English(영어)
<pre><code>
public boolean checkExtract1(String searchTarget, String regex){
    Pattern pattern = Pattern.compile(regex);
    Matcher matcher = pattern.matcher(searchTarget);
    String result = "";
    String[] temp = new String[4];

    boolean ischeckedExtract = false;

    while (matcher.find()) {
        System.out.println("checkExtract1");

        result = matcher.group(0);
        result = result.replaceAll(" (a.m.|p.m.)", "");

        temp = result.split(" ");

        String[] temp_time = new String[2];
        temp_time = temp[2].split(":");

        String temp_regex = "(a.m.|p.m.)";
        int ap = checkAMPM(searchTarget, temp_regex);

        if (ap == 1) {
            calA = "오전";
            calYear = curYear;
            calMonth = mMap.get(temp[0]);
            calDay = Integer.parseInt(temp[1]);
            calHour = Integer.parseInt(temp_time[0]) % 12;
            calMinute = Integer.parseInt(temp_time[1]);
        } else if (ap == 2) {
            calA = "오후";
            calYear = curYear;
            calMonth = mMap.get(temp[0]);
            calDay = Integer.parseInt(temp[1]);
            calHour = Integer.parseInt(temp_time[0]) % 12 + 12;
            calMinute = Integer.parseInt(temp_time[1]);
        }

        compareMonth();
        changeDate();

        ischeckedExtract = true;
   
    return ischeckedExtract;
}


public void compareMonth() {
    if (curMonth * 43200 + curDay * 1440 + curHour * 60 + curMinute >= calMonth * 43200 + calDay * 1440 + calHour * 60 + calMinute) {
        calYear = calYear + 1;
    }
}

public void changeDate() {

    calHour += calMinute / 60;
    calMinute = calMinute % 60;

    calDay += calHour / 24;
    calHour = calHour % 24;

    int day_num = days[curMonth];
    calMonth += calDay == day_num ? 0 : calDay / day_num;
    calDay = calDay % day_num == 0 ? day_num : calDay % day_num;

    calYear += calMonth / 13;
    calMonth = calMonth % 12 == 0 ? 12 : calMonth % 12;
    calMonth = calMonth % 12 == 0 ? 12 : calMonth % 12;
}
</pre></code>