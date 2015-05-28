 public void saveSnapshotToExcel() {

        try {
            
                        
            File scrFile = ((TakesScreenshot) Driver.driver).getScreenshotAs(OutputType.FILE);
            // Now you can do whatever you need to do with it, for example copy
            // somewhere
            try {
                FileUtils.copyFile(scrFile, new File(System.getProperty("user.dir") + "/" + GenericConstants.REPORT
                        + "/" + GenericConstants.APPLICATION + "/" + GenericConstants.MODULE + "/" + "temp_snapshot.png"));

            } catch (IOException e) {
                e.printStackTrace();
            }
            
            

            // HSSFWorkbook my_workbook = new HSSFWorkbook();
            // HSSFSheet my_sheet = my_workbook.createSheet("MyBanner");

            /* Read the input image into InputStream */
            
            InputStream my_banner_image = new FileInputStream(System.getProperty("user.dir") + "/" + GenericConstants.REPORT
                    + "/" + GenericConstants.APPLICATION + "/" + GenericConstants.MODULE + "/" + "temp_snapshot.png");
            // System.out.println("Hello");

            /* Convert Image to byte array */
            
            byte[] bytes = IOUtils.toByteArray(my_banner_image);

            /* Add Picture to workbook and get a index for the picture */

            int my_picture_id = workbook.addPicture(bytes, Workbook.PICTURE_TYPE_JPEG);

            /* Close Input Stream */

            my_banner_image.close();

            /* Create the drawing container */

            XSSFDrawing drawing = sheet.createDrawingPatriarch();

            /* Create an anchor point */

            ClientAnchor my_anchor = new XSSFClientAnchor();

            /*
             * Define top left corner, and we can resize picture suitable from
             * there
             */

            my_anchor.setCol1(1);

            if(GenericConstants.SCREENSHOTCOUNT==0)
            {
                my_anchor.setRow1(1);
            }
            else{
                my_anchor.setRow1(40*GenericConstants.SCREENSHOTCOUNT);
            }
            
            
            /* Invoke createPicture and pass the anchor point and ID */

            XSSFPicture my_picture = drawing.createPicture(my_anchor, my_picture_id);

            /* Call resize method, which resizes the image */

            my_picture.resize();

            /* Write changes to the workbook */

            FileOutputStream out = new FileOutputStream(new File(path));

            workbook.write(out);

            out.close();
            
            GenericConstants.SCREENSHOTCOUNT=GenericConstants.SCREENSHOTCOUNT+1;

        } catch (Exception e) {
            e.printStackTrace();

            System.out.println("Test Details Output is Unsuccessful");

        }

    }