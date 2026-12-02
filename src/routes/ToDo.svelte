<script>
	import { error } from "@sveltejs/kit";

 let todoIteam = $state('');
 let todoList = $state([]);
 

    
    function additeam(event) {
        event.preventDefault();

        todoList = [...todoList, {
            text: todoIteam,
            done: false
            
        }];
        
        todoIteam= '';
    }
    $inspect(todoList);
 function removeItem(event){
    try{
            if(event.target.value==true){ 
                let oldLi = event.target.parentNode
                //console.log(oldLi);
                let newP = document.createElement('p');
                for (const attr of oldLi.attributes) {
                    newP.setAttribute(attr.name, attr.value);
                }
                newP.append(...oldLi.childNodes);

                oldLi.replaceWith(newP);
            }else{
                let oldP = event.target.parentNode
                //console.log(oldP);
                let newLi = document.createElement('li');
                for (const attr of oldP.attributes) {
                    newLi.setAttribute(attr.name, attr.value);
                }
                newLi.append(...oldP.childNodes);

                oldP.replaceWith(newLi);
            }
        } catch {
            error;
            console.log (error);
        }
    
 }
</script>



<form onsubmit={additeam}>
    <input type ="text" name="todo-iteam" id="todo-iteam" bind:value={todoIteam}>
    <button type = 'submit'> Add To List </button>
</form>

<div class = "ww3">
    <ol>
        {#each todoList as item, index}
            <li class = "em" >
                <span class:done={item.done}>{item.text}</span>
                <input type="checkbox" bind:checked={item.done} onclick={()=> removeItem(event)}>
            </li>
        {/each}
    </ol>
</div>

<style> .em {
    padding: 0.5vw;
}

.done {
    color: gray;
    text-decoration: line-through;
}
</style>