<script setup lang="ts">
import facebook from "../icons/facebook.svg"
import github from "../icons/github.svg"
import x from "../icons/x.svg"
import youtube from "../icons/youtube.svg"

</script>






<template>
    <footer class="bg-slate-900 text-gray-300 py-8 mt-12  text-center ">
        <div class="max-w-7xl mx-auto px-8 text-center">
            <h3 class="text-xl font-bold text-white mb-2">
                AI Workspace
            </h3>
            <p>
                Vue.js + Tailwind CSS Dashboard Project
            </p>
        </div>
        <div class=" my-3">
            <nav class=" ">
                <ul class="flex justify-center gap-6 xl:gap-8 text-slate-300 font-medium whitespace-nowrap text-center">
                    <li>
                        <a href="#" class="hover:text-white transition">
                            Dashboard
                        </a>
                    </li>
                    <li>
                        <a href="#" class="hover:text-white transition">
                            AI Tools
                        </a>
                    </li>
                    <li>
                        <a href="#" class="hover:text-white transition">
                            Conversations
                        </a>
                    </li>
                    <li>
                        <a href="#" class="hover:text-white transition">
                            Settings
                        </a>
                    </li>
                </ul>
            </nav>
        </div>
        <div class=" my-3  md:mx-40    md:flex justify-between">
            <p class="mb-4 ">Copyright @2026</p>

            <div class="flex justify-center gap-6 
            
            ">
              <a href="#" >
                 <img :src="facebook" alt="facebook" class="w-6 h-6 " />
              </a>

              <a href="#">
                 <img :src="x" alt="X" class="w-6 h-6" />
              </a>

             <a href="#">
                 <img :src="youtube" alt="Youtube" class="w-6 h-6" />
             </a>

             <a href="#">
                 <img :src="github" alt="Github" class="w-6 h-6" />
             </a>
         </div>

        </div>
    </footer>
</template>