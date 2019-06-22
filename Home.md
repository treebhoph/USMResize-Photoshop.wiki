Welcome to the USMResize-Photoshop wiki!
`<?php

class MenuNav extends Core\Web\Controllers\Module {
		
			public function onLoad() {
			
				$this->addJS( "files/menu.js" );
				$this->addCss( "files/menu.css" );
			}
			
			public function onPost() {
				if($this->isPostBack()){
					
				}
			}
		}

?>`