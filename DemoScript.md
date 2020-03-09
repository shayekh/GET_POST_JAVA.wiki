import java.util.regex.Matcher
import java.util.regex.Pattern

class DemoScript {

    static void main(args)
    {

        def tablePattern, tableMatcher, rowsPattern, rowMatcher,
        col1Pattern,col1Matcher,col2Pattern,col2Matcher,col3Pattern,col3Matcher,col4Pattern,col4Matcher
        def tableData
        def getUrl="https://en.wikipedia.org/wiki/List_of_members_of_the_18th_Bundestag"

        def result = new StringBuilder()
        URL url = new URL(getUrl)
        HttpURLConnection conn = (HttpURLConnection) url.openConnection()
        conn.setRequestMethod("GET")
        def rd = new BufferedReader(new InputStreamReader(conn.getInputStream()))
        def line
        while ((line = rd.readLine()) != null) {
            result.append("\n" + line)
        }
        rd.close()


        tablePattern = Pattern.compile("(?ism)^<table.+>.+</table>\$")
        tableMatcher = tablePattern.matcher(result)


        if (tableMatcher.find()) {
            tableData = tableMatcher.group(0)
            // return tableData
        }



        rowsPattern = Pattern.compile "(?ism)<tr>.+?</tr>"
        rowMatcher = rowsPattern.matcher(tableData)
        // println(tableData)

        while (rowMatcher.find()) {

            def row = rowMatcher.group(0)
           // println(rowMatcher.group(0))
//            col1Pattern=Pattern.compile("^(?ism)^<td .+?>.+?</td>\$")
//            col1Matcher=col1Pattern.matcher(rowMatcher.group(0))
//            while(col1Matcher.find())
//            {
//                println(col1Matcher.group(0))
//            }

            col1Pattern=Pattern.compile("(?ism)<td\\s+.+?>.+?title.+?>(.+?)<\\/a>")
            col1Matcher=col1Pattern.matcher(row)

            col2Pattern=Pattern.compile("(?ism)<td>([0-9]{4})<\\/td>")
            col2Matcher=col2Pattern.matcher(row)


            col3Pattern=Pattern.compile("<td>([A-Z ]+)<\\/td>")
            col3Matcher=col3Pattern.matcher(row)

            col4Pattern=Pattern.compile("<td>([A-Z].+[a-z])<\\/td>")
            col4Matcher=col4Pattern.matcher(row)




            //^(?ism)^<td .+?>.+?</td>$
            if(col1Matcher.find())
            {
                print(col1Matcher.group(1)+" ")
            }

            if(col2Matcher.find())
            {
                print(col2Matcher.group(1)+" ")
            }
            if(col3Matcher.find())
            {
                print(col3Matcher.group(1)+" ")
            }
            if(col4Matcher.find())
            {
                print(col4Matcher.group(1)+" ")
            }
            println()


        }
       //println(rowDataStringBuilder)



    }
}

* 1. * * ``