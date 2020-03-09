import java.util.regex.Pattern

class DemoScript2 {

    static void main(args) {


        def getUrl = "https://www2.camara.leg.br/deputados/pesquisa/layouts_deputados_resultado_pesquisa?nome=&Partido=QQ&UF=QQ&SX=QQ&Legislatura=56&condic=QQ&ordem=nome&foto=foto&forma=lista&Pesquisa=Search"
        def boxPattern, boxMatcher,boxData,namePattern,nameMatcher
        def imgPattern,imgMatcher,idPattern,idMatcher,fMatcher,fPattern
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
        //println(result)
        //boxPattern = Pattern.compile("(?ism)<div class=\"lista-deputados-foto\".+?>.+?@camara\\.leg\\.br.+?<\\/a>\\s+<\\/div>\\s+<\\/div>|<div class=\"lista-deputados-foto\".+?>.+?<div\\sclass=\"ocorrencia\">")
        boxPattern = Pattern.compile("(?ism)<div class=\"lista.+?<\\/div>\\s*<\\/div>")
        boxMatcher = boxPattern.matcher(result)
        def i = 0


        while (boxMatcher.find()) {

            boxData = boxMatcher.group(0)
            //return tableData
           //println(boxData)

            namePattern=Pattern.compile("<strong>(.+?)<\\/strong>")
            nameMatcher=namePattern.matcher(boxData)

            imgPattern=Pattern.compile("<img.+?src.+?src=\"(.+?)\".+?\\/>")
            imgMatcher=imgPattern.matcher(boxData)

            idPattern=Pattern.compile("(?ism)<div\\sclass=\"info-deputado\">\\s+(.+?)<br \\/>")
            idMatcher=idPattern.matcher(boxData)

            fPattern=Pattern.compile("(?ism)<div\\sclass=\"info-deputado\">(.+?)<br \\/>\\s+(.+?)<br \\/>")
            fMatcher=fPattern.matcher(boxData)



            if(nameMatcher.find())
            {
                println(nameMatcher.group(1))
            }

            if(imgMatcher.find())
            {
                println(imgMatcher.group(1))

            }

            if(idMatcher.find())
            {
                println(idMatcher.group(1))

            }
//
            if(fMatcher.find())
            {
                println(fMatcher.group(2))
            }


            i++
        }

        print(i)


    }
}
