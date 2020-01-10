### 方法一
后端修改代码

      response.setContentType("application/pdf");
      response.setCharacterEncoding("UTF-8");

前端代码

      const aTag = document.createElement('a')
      aTag.href = FilePathPkg.fileBasePath + data.file_no + '.pdf'
      console.log(aTag.href,'======aTag.href==这是一个绝对路径===')
      aTag.click()

### 方法二 使用vue自带PDF预览插件 pdfjs(vue-pdf.js-demo)

      将pdf文件夹放在项目config/index.js中配置的assetsSubDirectory的asset,有时候是static这个目录下

      const pdfurl = FilePathPkg.fileBasePathDownload + data.file_no + '.pdf'
      console.log(pdfurl,'======pdfurl==这是一个绝对路径===')
      window.open('../../../../assets/pdf/web/viewer.html?file=' + pdfurl)
