<!DOCTYPE html>
<html>
    <head>
        <meta charset='utf-8'/>
        <title>Popup onLoad</title>
        <link rel="stylesheet" href="style.css" />
        <script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
        <script type="text/javascript">
            jQuery(document).ready(function () {

          
				jQuery('#getResp1').fadeIn();
				jQuery('#btn-1').click(function(){
					jQuery('#getResp1').fadeOut();
					jQuery('#getResp2').fadeIn();
					});
					jQuery('#close-btn-two').click(function(){
						jQuery('#getResp2').fadeOut();
						jQuery(".overlay").fadeOut("slow");
						});
						jQuery('#close-btn').click(function(){
						jQuery('#getResp1').fadeOut();
						jQuery(".overlay").fadeOut("slow");
						});
						

            });
	
        </script> 
        
    
    </head>
    <body>
<div class="overlay"></div>
        <div id="getResPop">
            <div id="getResp1" style="display:none;">
             <div class="my_popup_close-btn"><a href="javascript:void(0);" id="close-btn">Close</a></div>
                <img src="images/site-logo.png" alt="" class="fr mar-top15">
                <p>Are you looking to <br/><strong>grow</strong> your <strong>business online?</strong></p>
                <div class="Yes-btn"><a href="javascript:void(0);"  id="btn-1">Yes!</a></div>
                <div class="No-btn"><a href="javascript:void(0);" id="close-btn">No</a></div>
            </div>
         	<div id="getResp2" style="display:none;">
                    <div class="my_popup_close-btn"><a href="javascript:void(0);" id="close-btn-two">Close</a></div>

                    <div class="pop-up-left">
                        <p>Stay updated on<br/>
                            the <strong><u>latest news<br/>
                                    and tips</u></strong> for <br/>
                            <strong>marketing</strong> your <br/>
                            business <strong>online!</strong></p>
                    </div>
                    <div class="pop-up-right">
                        <img src="images/site-logo.png" alt="" class="mar-top15 fr">
                        <form accept-charset="utf-8" action=""
                              method="post">
                            <input type="text" class="getResp2-email" name="email" placeholder="ENTER YOUR MAIL ADDRESS"></input>
                            <input type="hidden" name="webform_id" value="" />
                            <input type="submit" value="Send Tips" class="getResp2-button" name="submit"></input>

                        </form>
                    </div>
                    <p class="fr">*We do not sell or share our customer/viewer information.</p>
                </div>
		</div>
</body>
</html>