The Typesetter menu is detailled in [Version-5.2-Wiki](https://github.com/gtbu/Typesetter5.2/wiki/Menu-options).

Some users may want to use submenus in a sidebar. In menu.php 150 stands

public function GetSubMenu($arg='',$info=false,$search_level=0){
		global $page;
		$this->curr_menu = $arg;
		$source_menu_array = $this->GetMenuArray($arg);
        $search_level = 0; // 0 = full-submenu, 1 only 1. sublevel, 2 only 2. level 
		$reset_level = 0;
		if( !empty($search_level) ){
			$reset_level = max(0,$search_level-1);
		}

Therefore a more flexible function
public function GetSubMenu($arg='', $info=false, $search_level=0){
    global $page;
    $this->curr_menu = $arg;
    $source_menu_array = $this->GetMenuArray($arg);
    $mlevel = $search_level;
    $search_level = $mlevel;
    $reset_level = 0;
    if( !empty($search_level) ){
        $reset_level = max(0,$search_level-1);
    }
  
GetSubMenu('arg', false, 1); // $search_level will be 1
GetSubMenu('arg', false, 2); // $search_level will be 2
GetSubMenu('arg'); // $search_level will be 0 (default value)

Also : <?php gpOutput::Get('BottomSubMenu');  ?>	